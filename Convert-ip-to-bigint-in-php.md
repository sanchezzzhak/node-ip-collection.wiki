
```php
class IpHelper
{
    /**
     * @param string $ip
     * @return bool
     */
    public static function isValid(string $ip): bool
    {
        return static::isValidV4($ip) || static::isValidV6($ip);
    }

    /**
     * @param string $ip
     * @return string|null
     */
    public static function caseIp2long(string $ip): ?string
    {
        if (static::isValidV4($ip)) {
            return (string)ip2long($ip);
        }

        if (static::isValidV6($ip)) {

            if (!function_exists('bcadd')) {
                throw new RuntimeException('BCMATH extension not installed!');
            }

            $ipN = inet_pton($ip);
            $bin = '';
            $countIpN = strlen($ipN);

            for ($bit = $countIpN - 1; $bit >= 0; $bit--) {
                $bin = sprintf('%08b', ord($ipN[$bit])) . $bin;
            }

            $dec = '0';
            $countBin = strlen($bin);
            for ($i = 0; $i < $countBin; $i++) {
                $dec = bcmul($dec, '2', 0);
                $dec = bcadd($dec, $bin[$i], 0);
            }

            return $dec;
        }


        return null;
    }


    /**
     * @param string $dec
     * @param bool $isIpV6
     * @return string
     */
    public static function caseLong2ip(string $dec, bool $isIpV6 = false): string
    {
        if ($isIpV6) {
            if (!function_exists('bcadd')) {
                throw new \RuntimeException('BCMATH extension not installed!');
            }
            $bin = '';
            do {
                $bin = bcmod($dec, '2') . $bin;
                $dec = bcdiv($dec, '2', 0);
            } while (bccomp($dec, '0'));
            $bin = str_pad($bin, 128, '0', STR_PAD_LEFT);
            $ip = [];
            for ($bit = 0; $bit <= 7; $bit++) {
                $bin_part = substr($bin, $bit * 16, 16);
                $ip[] = dechex(bindec($bin_part));
            }
            $ip = implode(':', $ip);

            return (string)inet_ntop(inet_pton($ip));

        }

        return (string)long2ip((int)$dec);
    }


    /**
     * @param string $ip
     * @return bool
     */
    public static function isValidV4(string $ip): bool
    {
        return (bool)filter_var($ip, FILTER_VALIDATE_IP, FILTER_FLAG_IPV4);
    }

    /**
     * @param string $ip
     * @return bool
     */
    public static function isValidV6(string $ip): bool
    {
        return (bool)filter_var($ip, FILTER_VALIDATE_IP, FILTER_FLAG_IPV6);
    }


}
```