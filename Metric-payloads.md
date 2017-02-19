#### host/upload
```json
{
  "agent_version": "1.3.6",
  "app_environment": "",
  "app_name": "test_server",
  "app_version": "",
  "build_id": "e633f83a1b4d1702a4e5a7ab433f4145f312583a",
  "host_name": "d",
  "payload": {
    "messages": [
      {
        "content": {
          "category": "memory",
          "id": "2b1999f9128756fa7587e3f9726717351c99ea04",
          "measurement": {
            "breakdown": null,
            "id": "9dc80612ac81c152f518a53eaa8801b1ab477b0d",
            "timestamp": 1487532825,
            "trigger": "timer",
            "value": 5912
          },
          "name": "Max RSS",
          "type": "state",
          "unit": "kilobyte"
        },
        "topic": "metric"
      },
      {
        "content": {
          "category": "memory",
          "id": "b37ed48d4f243971e69812473ba0ebe158c51087",
          "measurement": {
            "breakdown": null,
            "id": "97dc026999c32afe30c01bc8694619fb43fa856e",
            "timestamp": 1487532825,
            "trigger": "timer",
            "value": 5912
          },
          "name": "Current RSS",
          "type": "state",
          "unit": "kilobyte"
        },
        "topic": "metric"
      },
      {
        "content": {
          "category": "memory",
          "id": "3ed01880652cb1210c11a1fe58e400d2ab6b1c05",
          "measurement": {
            "breakdown": null,
            "id": "598a7cf8c29e9653aa57b99c19819dfb70a68fa8",
            "timestamp": 1487532825,
            "trigger": "timer",
            "value": 188052
          },
          "name": "VM Size",
          "type": "state",
          "unit": "kilobyte"
        },
        "topic": "metric"
      },
      {
        "content": {
          "category": "memory",
          "id": "9bde1706b65b9248b2a609334940a4f4a8b71d31",
          "measurement": {
            "breakdown": null,
            "id": "757356387131dadb0d6732b7827f3e333e3f218a",
            "timestamp": 1487532825,
            "trigger": "timer",
            "value": 696488
          },
          "name": "Allocated memory",
          "type": "state",
          "unit": "byte"
        },
        "topic": "metric"
      },
      {
        "content": {
          "category": "memory",
          "id": "d9356a31f60fbdb8ebd3c3e622cf3153f9f8a278",
          "measurement": {
            "breakdown": null,
            "id": "cc001d436456c0964ec4f0a10ae07d80df7a4398",
            "timestamp": 1487532825,
            "trigger": "timer",
            "value": 565248
          },
          "name": "Heap idle",
          "type": "state",
          "unit": "byte"
        },
        "topic": "metric"
      },
      {
        "content": {
          "category": "memory",
          "id": "e5a3ccdab7d20334dc87368b5ea26696b8ada89d",
          "measurement": {
            "breakdown": null,
            "id": "1f99ae146191ad52161cfdb8bb308a10ec462360",
            "timestamp": 1487532825,
            "trigger": "timer",
            "value": 1171456
          },
          "name": "Heap non-idle",
          "type": "state",
          "unit": "byte"
        },
        "topic": "metric"
      },
      {
        "content": {
          "category": "memory",
          "id": "bb5d5e40d295910092159319c045bd7f7443c0e3",
          "measurement": {
            "breakdown": null,
            "id": "663325a8df04f8b3103e7f94ba6b45c4b7faae56",
            "timestamp": 1487532825,
            "trigger": "timer",
            "value": 6437
          },
          "name": "Heap objects",
          "type": "state",
          "unit": ""
        },
        "topic": "metric"
      },
      {
        "content": {
          "category": "gc",
          "id": "39ca763678912509ce590a925073100f25baf0d7",
          "measurement": {
            "breakdown": null,
            "id": "ff220dd419c32cb4d318a0fdd012dcb2e0136209",
            "timestamp": 1487532825,
            "trigger": "timer",
            "value": 0
          },
          "name": "GC CPU fraction",
          "type": "state",
          "unit": ""
        },
        "topic": "metric"
      },
      {
        "content": {
          "category": "runtime",
          "id": "238f7251531c20a3d2e5e997634a871bc16f71dc",
          "measurement": {
            "breakdown": null,
            "id": "6bb7cb150a8e0c1af3c95cc5c05c81273b2a73ef",
            "timestamp": 1487532825,
            "trigger": "timer",
            "value": 15
          },
          "name": "Number of goroutines",
          "type": "state",
          "unit": ""
        },
        "topic": "metric"
      },
      {
        "content": {
          "category": "cpu-profile",
          "id": "0ee7d6e81d631ae6db8682f2080015793d3cf54f",
          "measurement": {
            "breakdown": {
              "children": [],
              "measurement": 0,
              "name": "root",
              "num_samples": 0
            },
            "id": "97dc637983cb5332ca108c09ec1ad532aa3c5b82",
            "timestamp": 1487532835,
            "trigger": "timer",
            "value": 0
          },
          "name": "CPU usage",
          "type": "profile",
          "unit": "percent"
        },
        "topic": "metric"
      },
      {
        "content": {
          "category": "cpu-profile",
          "id": "0ee7d6e81d631ae6db8682f2080015793d3cf54f",
          "measurement": {
            "breakdown": {
              "children": [],
              "measurement": 0,
              "name": "root",
              "num_samples": 0
            },
            "id": "85b8399a9a7810e13e2c7192c4422b66fbe49089",
            "timestamp": 1487532850,
            "trigger": "timer",
            "value": 0
          },
          "name": "CPU usage",
          "type": "profile",
          "unit": "percent"
        },
        "topic": "metric"
      },
      {
        "content": {
          "category": "memory-profile",
          "id": "6e9a0975088867c896d4a81860a3e4f75f1ad624",
          "measurement": {
            "breakdown": {
              "children": [
                {
                  "children": [
                    {
                      "children": [
                        {
                          "children": [
                            {
                              "children": [
                                {
                                  "children": [
                                    {
                                      "children": [],
                                      "measurement": 525440,
                                      "name": "runtime.hashGrow (/usr/local/go/src/runtime/hashmap.go:880)",
                                      "num_samples": 228
                                    }
                                  ],
                                  "measurement": 525440,
                                  "name": "runtime.mapassign (/usr/local/go/src/runtime/hashmap.go:511)",
                                  "num_samples": 228
                                }
                              ],
                              "measurement": 525440,
                              "name": "net/http.init.1 (/usr/local/go/src/net/http/h2_bundle.go:2411)",
                              "num_samples": 228
                            }
                          ],
                          "measurement": 525440,
                          "name": "net/http.init (/usr/local/go/src/net/http/transport.go:2184)",
                          "num_samples": 228
                        }
                      ],
                      "measurement": 525440,
                      "name": "main.init (/home/d/projects/go/src/github.com/auto-profile/server/main.go:25)",
                      "num_samples": 228
                    }
                  ],
                  "measurement": 525440,
                  "name": "runtime.main (/usr/local/go/src/runtime/proc.go:174)",
                  "num_samples": 228
                }
              ],
              "measurement": 525440,
              "name": "root",
              "num_samples": 228
            },
            "id": "ac924c8a7abcc9e954937063f260f45cb128eab4",
            "timestamp": 1487532855,
            "trigger": "timer",
            "value": 525440
          },
          "name": "Heap allocation",
          "type": "profile",
          "unit": "byte"
        },
        "topic": "metric"
      },
      {
        "content": {
          "category": "cpu-profile",
          "id": "0ee7d6e81d631ae6db8682f2080015793d3cf54f",
          "measurement": {
            "breakdown": {
              "children": [],
              "measurement": 0,
              "name": "root",
              "num_samples": 0
            },
            "id": "e6d5139b2db41000f7634aea2469e56291e0c517",
            "timestamp": 1487532860,
            "trigger": "timer",
            "value": 0
          },
          "name": "CPU usage",
          "type": "profile",
          "unit": "percent"
        },
        "topic": "metric"
      }
    ]
  },
  "run_id": "ec0b54537a290c56547fc5cb095c7a4cad167a37",
  "run_ts": 1487532825,
  "runtime_type": "go",
  "runtime_version": "go1.8",
  "sent_at": 1487532870
}
```