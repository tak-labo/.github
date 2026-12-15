# TAK laboratory

Open-source tools for running infrastructure as code: power, racks, monitoring, identity and certificates.
Based in Japan.

インフラをコードで運用するためのオープンソースツールを公開しています。対象は電源、ラック、監視、認証、証明書です。拠点は日本です。

## Power & monitoring / 電源と監視

| Repository | Description | 説明 |
|---|---|---|
| [ansible-raritan-collection](https://github.com/tak-labo/ansible-raritan-collection) | Ansible Collection for managing Raritan PDUs (`taklabo.raritan_xerus` on Ansible Galaxy) | Raritan PDU を管理する Ansible Collection(Ansible Galaxy で公開中) |
| [zabbix-templates](https://github.com/tak-labo/zabbix-templates) | Zabbix 8.0 templates for PDUs and UPSes, each with a dashboard | PDU と UPS 向けの Zabbix 8.0 テンプレート(ダッシュボード付き) |

## NetBox plugins / NetBox プラグイン

| Repository | Description | 説明 |
|---|---|---|
| [netbox-pdu-control](https://github.com/tak-labo/netbox-pdu-control) | Manage and control PDUs from NetBox | NetBox から PDU を管理、操作する |
| [netbox-thermal-view](https://github.com/tak-labo/netbox-thermal-view) | Data center temperature on a floor map and rack thermal elevation | データセンターの温度を、フロアマップとラックの立面図で表示する |
| [netbox-bmc](https://github.com/tak-labo/netbox-bmc) | Server BMC integration for NetBox | NetBox でサーバーの BMC を扱う |

## Identity & certificates / 認証と証明書

| Repository | Description | 説明 |
|---|---|---|
| [terraform-provider-kanidm](https://github.com/tak-labo/terraform-provider-kanidm) | OpenTofu/Terraform provider for Kanidm | Kanidm を OpenTofu/Terraform で管理するプロバイダー |
| [step-ui](https://github.com/tak-labo/step-ui) | Web UI for Smallstep CA certificates and ACME | Smallstep CA の証明書と ACME を管理する Web UI |

## Security / セキュリティ

Please report vulnerabilities privately. See our [security policy](https://github.com/tak-labo/.github/blob/main/SECURITY.md).

脆弱性は非公開で報告してください。詳しくは[セキュリティポリシー](https://github.com/tak-labo/.github/blob/main/SECURITY.md)をご覧ください。
