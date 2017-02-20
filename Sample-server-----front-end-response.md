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
		}, {
			"id": "887545d86b1df351af0bd34403ddfe0ac709816f",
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
			"timestamp": 1487615307
		}, {
			"id": "ce5c07cbda976e78aa0f78b4b07af676eb8ec38d",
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
			"timestamp": 1487615607
		}, {
			"id": "54aa2e57f5476350ee7cdb790bcdac98ad0a7649",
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
			"timestamp": 1487615907
		}, {
			"id": "56f04a7cfd6957c18f9365476e5d133e899e70de",
			"host_name": "ip-10-4-101-78",
			"runtime_type": "go",
			"runtime_version": "go1.7.1",
			"app_version": "",
			"build_id": "66c39683ede5f0dce4ec870ebb1b806d3917c1ca",
			"run_id": "8e45d275175fb4fd878d69682f5759bb50d38414",
			"agent_version": "1.3.4",
			"trigger": "anomaly",
			"value": 13.49999999999999,
			"breakdown": {
				"children": [{
					"children": [{
						"children": [{
							"children": [{
								"children": [{
									"children": [{
										"children": [{
											"children": [{
												"children": [{
													"children": [{
														"children": [{
															"children": [{
																"children": [{
																	"children": [{
																		"children": [{
																			"children": [{
																				"children": [{
																					"children": [{
																						"children": [{
																							"children": [],
																							"measurement": 3.0000000000000013,
																							"name": "crypto/sha1.blockAVX2 (/usr/local/go/src/crypto/sha1/sha1block_amd64.s:1458)"
																						}],
																						"measurement": 3.0000000000000013,
																						"name": "crypto/sha1.block (/usr/local/go/src/crypto/sha1/sha1block_amd64.go:29)"
																					}],
																					"measurement": 3.1000000000000014,
																					"name": "crypto/sha1.(*digest).Write (/usr/local/go/src/crypto/sha1/sha1.go:75)"
																				}],
																				"measurement": 3.1000000000000014,
																				"name": "crypto/hmac.(*hmac).Write (/usr/local/go/src/crypto/hmac/hmac.go:54)"
																			}],
																			"measurement": 3.1000000000000014,
																			"name": "crypto/tls.tls10MAC.MAC (/usr/local/go/src/crypto/tls/cipher_suites.go:226)"
																		}],
																		"measurement": 3.1000000000000014,
																		"name": "crypto/tls.(*tls10MAC).MAC (<autogenerated>:8)"
																	}],
																	"measurement": 3.1000000000000014,
																	"name": "crypto/tls.(*halfConn).decrypt (/usr/local/go/src/crypto/tls/conn.go:344)"
																}, {
																	"children": [{
																		"children": [{
																			"children": [],
																			"measurement": 1.4000000000000001,
																			"name": "crypto/cipher.xorBytes (/usr/local/go/src/crypto/cipher/xor.go:55)"
																		}],
																		"measurement": 1.9,
																		"name": "crypto/cipher.(*cbcDecrypter).CryptBlocks (/usr/local/go/src/crypto/cipher/cbc.go:135)"
																	}, {
																		"children": [{
																			"children": [],
																			"measurement": 3.200000000000001,
																			"name": "crypto/aes.(*aesCipherAsm).Decrypt (/usr/local/go/src/crypto/aes/cipher_amd64.go:65)"
																		}],
																		"measurement": 3.9000000000000017,
																		"name": "crypto/cipher.(*cbcDecrypter).CryptBlocks (/usr/local/go/src/crypto/cipher/cbc.go:134)"
																	}],
																	"measurement": 5.8,
																	"name": "crypto/tls.(*halfConn).decrypt (/usr/local/go/src/crypto/tls/conn.go:309)"
																}],
																"measurement": 9.299999999999994,
																"name": "crypto/tls.(*Conn).readRecord (/usr/local/go/src/crypto/tls/conn.go:631)"
															}, {
																"children": [{
																	"children": [{
																		"children": [],
																		"measurement": 1.0999999999999999,
																		"name": "net.(*conn).Read (/usr/local/go/src/net/net.go:173)"
																	}],
																	"measurement": 1.0999999999999999,
																	"name": "crypto/tls.(*block).readFromUntil (/usr/local/go/src/crypto/tls/conn.go:472)"
																}],
																"measurement": 1.0999999999999999,
																"name": "crypto/tls.(*Conn).readRecord (/usr/local/go/src/crypto/tls/conn.go:619)"
															}],
															"measurement": 10.599999999999993,
															"name": "crypto/tls.(*Conn).Read (/usr/local/go/src/crypto/tls/conn.go:1109)"
														}],
														"measurement": 10.699999999999992,
														"name": "net/http.(*persistConn).Read (/usr/local/go/src/net/http/transport.go:1261)"
													}],
													"measurement": 10.699999999999992,
													"name": "bufio.(*Reader).Read (/usr/local/go/src/bufio/bufio.go:199)"
												}],
												"measurement": 10.699999999999992,
												"name": "io.(*LimitedReader).Read (/usr/local/go/src/io/io.go:436)"
											}],
											"measurement": 10.699999999999992,
											"name": "net/http.(*body).readLocked (/usr/local/go/src/net/http/transfer.go:651)"
										}],
										"measurement": 10.699999999999992,
										"name": "net/http.(*body).Read (/usr/local/go/src/net/http/transfer.go:643)"
									}],
									"measurement": 10.699999999999992,
									"name": "net/http.(*bodyEOFSignal).Read (/usr/local/go/src/net/http/transport.go:1974)"
								}],
								"measurement": 10.699999999999992,
								"name": "io.copyBuffer (/usr/local/go/src/io/io.go:390)"
							}, {
								"children": [{
									"children": [{
										"children": [{
											"children": [{
												"children": [{
													"children": [],
													"measurement": 2.4,
													"name": "syscall.Syscall6 (/usr/local/go/src/syscall/asm_linux_amd64.s:53)"
												}],
												"measurement": 2.4,
												"name": "syscall.Pwrite (/usr/local/go/src/syscall/zsyscall_linux_amd64.go:1389)"
											}],
											"measurement": 2.4,
											"name": "os.(*File).pwrite (/usr/local/go/src/os/file_unix.go:275)"
										}],
										"measurement": 2.4,
										"name": "os.(*File).WriteAt (/usr/local/go/src/os/file.go:166)"
									}],
									"measurement": 2.4,
									"name": "github.com/Getsidecar/medusa/vendor/github.com/aws/aws-sdk-go/service/s3/s3manager.(*dlchunk).Write (/Users/zach/Desktop/projects/go/src/github.com/Getsidecar/medusa/vendor/github.com/aws/aws-sdk-go/service/s3/s3manager/download.go:391)"
								}],
								"measurement": 2.4,
								"name": "io.copyBuffer (/usr/local/go/src/io/io.go:392)"
							}],
							"measurement": 13.099999999999993,
							"name": "io.Copy (/usr/local/go/src/io/io.go:360)"
						}],
						"measurement": 13.099999999999993,
						"name": "github.com/Getsidecar/medusa/vendor/github.com/aws/aws-sdk-go/service/s3/s3manager.(*downloader).downloadChunk (/Users/zach/Desktop/projects/go/src/github.com/Getsidecar/medusa/vendor/github.com/aws/aws-sdk-go/service/s3/s3manager/download.go:269)"
					}],
					"measurement": 13.19999999999999,
					"name": "github.com/Getsidecar/medusa/vendor/github.com/aws/aws-sdk-go/service/s3/s3manager.(*downloader).downloadPart (/Users/zach/Desktop/projects/go/src/github.com/Getsidecar/medusa/vendor/github.com/aws/aws-sdk-go/service/s3/s3manager/download.go:226)"
				}, {
					"children": [],
					"measurement": 0.2,
					"name": "runtime.mcall (/usr/local/go/src/runtime/asm_amd64.s:240)"
				}, {
					"children": [],
					"measurement": 0.1,
					"name": "runtime.gcBgMarkWorker (/usr/local/go/src/runtime/mgc.go:1452)"
				}],
				"measurement": 13.49999999999999,
				"name": "root"
			},
			"timestamp": 1487615980
		}]
	}],
	"messages": []
}
```