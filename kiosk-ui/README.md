# KIOSK UI

消费者界面与本机运维页（Node web worker）的自动更新目录：`kiosk-ui.zip`、`latest.json`、`latest.json.sig`。机台的 agent 下载并校验后，组装成新 release 交给看门狗切换，失败自动回滚。发布方法见 [../kiosk-agent/PUBLISH.md](../kiosk-agent/PUBLISH.md) 的「发布 UI」一节。
