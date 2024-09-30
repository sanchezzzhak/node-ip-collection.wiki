1 You will need some dependencies
* axios `npm i axios`
* commander `npm i commander`
* node-ip-collection `npm i node-ip-collection`

2 create misc script for download database

.misc/generate-vpn-ips.js
```js

const {Command} = require('commander');
const { Address4, Address6 } = require('ip-address');

const axios = require('axios');
const fs = require('node:fs')
const readline = require('readline');

const COLLECTION_PATH = __dirname + '/output/'; // rename patch to own dir

const TMP_FILE_SPAM_BOT = COLLECTION_PATH + 'tmp-spambot-iplist.txt';
const TMP_FILE_DATACENTER = COLLECTION_PATH + 'tmp-datacenter-iplist.txt';
const TMP_FILE_VPN = COLLECTION_PATH + 'tmp-vpn-iplist.txt';
const TMP_FILE_VPN_NAME = COLLECTION_PATH + 'tmp-vpn-name-iplist.txt';

const FILE_LAST_UPDATE = COLLECTION_PATH + 'lastupdate-vpn.json';
const FILE_VPN = COLLECTION_PATH + 'vpn_collection.json';
const FILE_SPAM_BOT = COLLECTION_PATH + 'spambot_collection.json';

const program = new Command();

const SPAM_BOT_URL = 'https://raw.githubusercontent.com/stamparm/ipsum/refs/heads/master/ipsum.txt';
const VPN_URL = 'https://raw.githubusercontent.com/X4BNet/lists_vpn/refs/heads/main/output/vpn/ipv4.txt';
const DATACENTER_URL = 'https://raw.githubusercontent.com/X4BNet/lists_vpn/refs/heads/main/output/datacenter/ipv4.txt';
const GOOGLEBOT_URL = 'https://developers.google.com/search/apis/ipranges/googlebot.json';
const GOOGLEBOT_CRAWLER_URL = 'https://developers.google.com/search/apis/ipranges/special-crawlers.json';
const AMAZON_URL = 'https://ip-ranges.amazonaws.com/ip-ranges.json';
const VPN_NAME_URL = 'https://raw.githubusercontent.com/az0/vpn_ip/refs/heads/main/data/output/ip.txt';

const stageUpdate = () => {
	if (!fs.existsSync(FILE_LAST_UPDATE)) {
		return true;
	}

	const currentDate = new Date();
	const stageUpdateData = JSON.parse(fs.readFileSync(FILE_LAST_UPDATE, {encoding: 'utf8'}));
	const lastUpdateDate = new Date(stageUpdateData.lastUpdate);
	return currentDate.getDay() !== lastUpdateDate.getDay();
}

const stageUpdateStore = () => {
	const data = {
		lastUpdate: (new Date()).toISOString(),
	};
	fs.writeFileSync(FILE_LAST_UPDATE, JSON.stringify(data));
	console.log('update stage', data)
};

const downloads = async () => {
	console.log('download fixtures start');
	const opts = {responseType: 'blob'};
	const promises = [
		axios.get(SPAM_BOT_URL, opts).then((res) => fs.writeFileSync(TMP_FILE_SPAM_BOT, res.data)),
		axios.get(VPN_URL, opts).then((res) => fs.writeFileSync(TMP_FILE_VPN, res.data)),
		axios.get(DATACENTER_URL, opts).then((res) => fs.writeFileSync(TMP_FILE_DATACENTER, res.data)),
		axios.get(VPN_NAME_URL, opts).then((res) => fs.writeFileSync(TMP_FILE_VPN_NAME, res.data)),
	];
	await Promise.all(promises);
	console.log('download fixtures complete');
};

/**
 * @param {string} line
 * @return {string}
 */
const getVpnName = (line) => {
	if (/protonvpn|proton.me/.test(line)) {
		return '2';
	}
	if (/nordvpn/.test(line)) {
		return '3';
	}
	if (/1clickvpn/.test(line)) {
		return '4'
	}
	if (/hola|holax/.test(line)) {
		return '5'
	}
	if (/windscribe|whiskergalaxy/.test(line)) {
		return '6'
	}
	if (/\.ninja/.test(line)) {
		return '7'
	}
	if (/telleport/.test(line)) {
		return '8'
	}
	if (/setupvpn/.test(line)) {
		return '9'
	}
	if (/protect-my-ip|my-safe-net/.test(line)) {
		return '10'
	}
	return '1';
};

const grabRangeNameList = async (file) => {
	const rl = createStreamLine(file);
	const data = {};
	for await (const line of rl) {
		if (line !== '' && !line.includes('1.2.3.4')) {
			const ip = line.split(' ', 1);
			const name = getVpnName(line);
			if (data[name] === void 0) {
				data[name] = [];
			}
			data[name].push(ip[0]+'-'+ip[0]);
		}
	}
	rl.close();
	return data;
}

const generateRange = (list) => {
	const data = [];
	for(let line of list){
		const ip = new Address4(line);
		const start = ip.startAddress().address;
		const end = ip.endAddress().address;
		data.push(start + '-' + end);
	}
	return data;
};

const grabRangeList = async (file) => {
	const rl = createStreamLine(file);
	const data = [];
	for await (const line of rl) {
		if (line !== '') {
			data.push(line);
		}
	}
	rl.close();
	return generateRange(data);
}


const IP_SEPARATOR = '\n';

const prepareVpnList = async () => {
	const vpn = await grabRangeList(TMP_FILE_VPN);
	const datacenter = await grabRangeList(TMP_FILE_DATACENTER);

	const vpnName = await grabRangeNameList(TMP_FILE_VPN_NAME)
	if (vpnName['1'] && vpnName['1'].length) {
		vpn.concat(vpnName['1'])
	}

	const data = {
		"0": datacenter.join(IP_SEPARATOR),  // hosing and datacenter
		"1": vpn.join(IP_SEPARATOR),         // all vpn unknown name
	};

	for(let id in vpnName) {
		if (id === '1') {
			continue;
		}
		data[id] = [].concat(vpnName[id]).join(IP_SEPARATOR);
	}
	fs.writeFileSync(FILE_VPN, JSON.stringify(data));
	console.log('prepare/save vpn list complete');
};

const createStreamLine = (file) => {
	const fileStream = fs.createReadStream(file);
	return readline.createInterface({
		input: fileStream,
		crlfDelay: Infinity
	});
}

const prepareSpanList = async () => {
	const rl = createStreamLine(TMP_FILE_SPAM_BOT);
	const data = {};
	for await (const line of rl) {
		if (/^#/.test(line)) {
			continue;
		}
		const ipData = line.split('\t').filter(val => val !== '');
		if (ipData.length === 2) {
			const ip = ipData[0];
			const risk = ipData[1];
			if (data[risk] === void 0) {
				data[risk] = [];
			}
			data[risk].push(ip + '-' + ip);
		}
	}

	for (let risk in data) {
		data[risk] = data[risk].join(IP_SEPARATOR);
	}
	rl.close();
	fs.writeFileSync( FILE_SPAM_BOT, JSON.stringify(data));

	console.log('prepare/save spambot list complete');
}


program.description(`==========================================================
  The script prepare I VPN/DataCenter list from public ips list
  Usages:
  $> node .misc/generate-vpn-ips.js --force 1

==========================================================`)
	.option('-f, --force <string>', 'force update', '0')
	.action(async function () {
		const opts = this.opts();

		const isStageUpdate = String(opts.force) === '1' ? true : stageUpdate();
		if (isStageUpdate) {
			stageUpdateStore();
			await downloads();
		}

		await prepareSpanList();
		await prepareVpnList()

	});
program.parse(process.argv);

```

3 create script detect
```js
const fs = require('node:fs')
const IpCollection = require('node-ip-collection');

const ipSpamBotCollection = new IpCollection();
const ipVpnCollection = new IpCollection();


function loadCollectionVpn() {
  const path = __dirname + '/output/spambot_collection.json';
  const vpn_collection = JSON.parse(fs.readFileSync(path, 'utf-8'));;
  ipVpnCollection.clear();
  for (let vpnName in this.vpn_collection) {
    ipVpnCollection.loadFromString(vpn_collection[vpnName], vpnName);
  }
}

function loadCollectionSpambot() {
  const path = __dirname + '/output/spambot_collection.json';
  const spambot_collection = JSON.parse(fs.readFileSync(path, 'utf-8'));;
  ipSpamBotCollection.clear();
  for (let risk in spambot_collection) {
    ipSpamBotCollection.loadFromString(spambot_collection[risk], risk);
  }
}

function findVpnByIp(ip){
  const records = ipVpnCollection.lookup(ip, true);
  if (!records.length) {
    return [];
  }
  const vpnNames = {
    '0': 'datacenter',
    '1': 'vpn',
    '2': 'protonvpn',
    '3': 'nordvpn',
    '4': '1clickvpn',
    '5': 'holavpn',
    '6': 'windscribe',
    '7': 'ninja',
    '8': 'telleport',
    '9': 'setupvpn',
    '10': 'hide-my-ip',
  }
  const result = [];
  records.forEach((record) => {
    result.push(vpnNames[record] ?? 'unknown');
  })

  return result;
}

function findSpamBotByIp(ip) {
  return ipSpamBotCollection.lookup(ip, true);
}

loadCollectionVpn();
loadCollectionSpambot();

const ip = '';
const botResult = findSpamBotByIp(ip);
const vpnResult = findVpnByIp(ip);
console.log({botResult, vpnResult});  

```
