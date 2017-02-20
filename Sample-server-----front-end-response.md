The following is a snippet of a sample response that the front end project would receive from the API server:

```json
{
	"active_host_index": {
		"ip-10-4-101-78": true
	},
	"app_names": ["medusa_dev"],
	"host_names": ["ip-10-4-101-78"],
	"metrics": [{
		"id": "21d15dd41c7a64480be201771277d93b6b788ecc",
		"app_name": "medusa_dev",
		"host_name": "ip-10-4-101-78",
		"type": "profile",
		"category": "cpu-profile",
		"name": "CPU usage",
		"unit": "percent",
		"measurements": [{
			"id": "a6d46ff5d98859a76653cd9c9113993c29cbb998",
			"host_name": "ip-10-4-101-78",
			"runtime_type": "go",
			"runtime_version": "go1.7.1",
			"app_version": "",
			"build_id": "66c39683ede5f0dce4ec870ebb1b806d3917c1ca",
			"run_id": "77283de155f86b1d4bf986b78073fb0f8afc5a63",
			"agent_version": "1.3.4",
			"trigger": "timer",
			"value": 0,
			"breakdown": {
				"children": [],
				"measurement": 0,
				"name": "root"
			},
			"timestamp": 1487611715
		}, {
			"id": "047e1dbc4cd572ac1cfcc5e87abbdf42116a348f",
			"host_name": "ip-10-4-101-78",
			"runtime_type": "go",
			"runtime_version": "go1.7.1",
			"app_version": "",
			"build_id": "66c39683ede5f0dce4ec870ebb1b806d3917c1ca",
			"run_id": "77283de155f86b1d4bf986b78073fb0f8afc5a63",
			"agent_version": "1.3.4",
			"trigger": "timer",
			"value": 0,
			"breakdown": {
				"children": [],
				"measurement": 0,
				"name": "root"
			},
			"timestamp": 1487612015
		}, {
			"id": "add2189d666638b30f2b552a1c6c317550e3b619",
			"host_name": "ip-10-4-101-78",
			"runtime_type": "go",
			"runtime_version": "go1.7.1",
			"app_version": "",
			"build_id": "66c39683ede5f0dce4ec870ebb1b806d3917c1ca",
			"run_id": "77283de155f86b1d4bf986b78073fb0f8afc5a63",
			"agent_version": "1.3.4",
			"trigger": "timer",
			"value": 0,
			"breakdown": {
				"children": [],
				"measurement": 0,
				"name": "root"
			},
			"timestamp": 1487612315
		}, {
			"id": "44fae53ebb851cd456ee6ebad72b0f801c915487",
			"host_name": "ip-10-4-101-78",
			"runtime_type": "go",
			"runtime_version": "go1.7.1",
			"app_version": "",
			"build_id": "66c39683ede5f0dce4ec870ebb1b806d3917c1ca",
			"run_id": "77283de155f86b1d4bf986b78073fb0f8afc5a63",
			"agent_version": "1.3.4",
			"trigger": "timer",
			"value": 0,
			"breakdown": {
				"children": [],
				"measurement": 0,
				"name": "root"
			},
			"timestamp": 1487612615
		}, {
			"id": "aa95923abedc70e52eb402a0087cbeb4b836dda1",
			"host_name": "ip-10-4-101-78",
			"runtime_type": "go",
			"runtime_version": "go1.7.1",
			"app_version": "",
			"build_id": "66c39683ede5f0dce4ec870ebb1b806d3917c1ca",
			"run_id": "77283de155f86b1d4bf986b78073fb0f8afc5a63",
			"agent_version": "1.3.4",
			"trigger": "timer",
			"value": 0,
			"breakdown": {
				"children": [],
				"measurement": 0,
				"name": "root"
			},
			"timestamp": 1487612915
		}, {
			"id": "00a8b0ffdc557f39f4b8348cc0dc294c6cd8ade9",
			"host_name": "ip-10-4-101-78",
			"runtime_type": "go",
			"runtime_version": "go1.7.1",
			"app_version": "",
			"build_id": "66c39683ede5f0dce4ec870ebb1b806d3917c1ca",
			"run_id": "77283de155f86b1d4bf986b78073fb0f8afc5a63",
			"agent_version": "1.3.4",
			"trigger": "timer",
			"value": 0,
			"breakdown": {
				"children": [],
				"measurement": 0,
				"name": "root"
			},
			"timestamp": 1487613215
		}, {
			"id": "f6de76ee67c818e4b47ba76d5b9bc854a6a726f4",
			"host_name": "ip-10-4-101-78",
			"runtime_type": "go",
			"runtime_version": "go1.7.1",
			"app_version": "",
			"build_id": "66c39683ede5f0dce4ec870ebb1b806d3917c1ca",
			"run_id": "77283de155f86b1d4bf986b78073fb0f8afc5a63",
			"agent_version": "1.3.4",
			"trigger": "timer",
			"value": 0,
			"breakdown": {
				"children": [],
				"measurement": 0,
				"name": "root"
			},
			"timestamp": 1487613515
		}, {
			"id": "b10288030a5c7ca1d0d748b1786a0b0bda7ab155",
			"host_name": "ip-10-4-101-78",
			"runtime_type": "go",
			"runtime_version": "go1.7.1",
			"app_version": "",
			"build_id": "66c39683ede5f0dce4ec870ebb1b806d3917c1ca",
			"run_id": "77283de155f86b1d4bf986b78073fb0f8afc5a63",
			"agent_version": "1.3.4",
			"trigger": "timer",
			"value": 0,
			"breakdown": {
				"children": [],
				"measurement": 0,
				"name": "root"
			},
			"timestamp": 1487613815
		}, {
			"id": "f425fbfd589acc96261982213a1afe04a5b4151a",
			"host_name": "ip-10-4-101-78",
			"runtime_type": "go",
			"runtime_version": "go1.7.1",
			"app_version": "",
			"build_id": "66c39683ede5f0dce4ec870ebb1b806d3917c1ca",
			"run_id": "77283de155f86b1d4bf986b78073fb0f8afc5a63",
			"agent_version": "1.3.4",
			"trigger": "timer",
			"value": 0,
			"breakdown": {
				"children": [],
				"measurement": 0,
				"name": "root"
			},
			"timestamp": 1487614115
		}, {
			"id": "9d459ea10697f256dbbd595b9da61d320f731c8c",
			"host_name": "ip-10-4-101-78",
			"runtime_type": "go",
			"runtime_version": "go1.7.1",
			"app_version": "",
			"build_id": "66c39683ede5f0dce4ec870ebb1b806d3917c1ca",
			"run_id": "77283de155f86b1d4bf986b78073fb0f8afc5a63",
			"agent_version": "1.3.4",
			"trigger": "timer",
			"value": 0,
			"breakdown": {
				"children": [],
				"measurement": 0,
				"name": "root"
			},
			"timestamp": 1487614415
		}, {
			"id": "0a396853d91b092689f00b4a8d62c7184bed7d9f",
			"host_name": "ip-10-4-101-78",
			"runtime_type": "go",
			"runtime_version": "go1.7.1",
			"app_version": "",
			"build_id": "66c39683ede5f0dce4ec870ebb1b806d3917c1ca",
			"run_id": "8e45d275175fb4fd878d69682f5759bb50d38414",
			"agent_version": "1.3.4",
			"trigger": "timer",
			"value": 0,
			"breakdown": {
				"children": [],
				"measurement": 0,
				"name": "root"
			},
			"timestamp": 1487614702
		}, {
			"id": "fc9d5fba059ba38990722713340f00b40c1a026c",
			"host_name": "ip-10-4-101-78",
			"runtime_type": "go",
			"runtime_version": "go1.7.1",
			"app_version": "",
			"build_id": "66c39683ede5f0dce4ec870ebb1b806d3917c1ca",
			"run_id": "8e45d275175fb4fd878d69682f5759bb50d38414",
			"agent_version": "1.3.4",
			"trigger": "timer",
			"value": 0,
			"breakdown": {
				"children": [],
				"measurement": 0,
				"name": "root"
			},
			"timestamp": 1487615007
		}]
	}],
	"messages": []
}
```