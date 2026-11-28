# Rule Set Changes

- generated: 2026-11-28 15:25 UTC
- sing-box pinned: v1.14.0-beta.14

## AI evaluation

**本期要点**：变更集中在拒绝域名集，整体扩容；全局域名集略有增加，其余规则集基本稳定。

**质量与风险**：上游均正常，跳过率低；语义去重未见异常。但拒绝域名二进制变更远超规则净变化，疑似排序或序列化波动。

**建议**：核对拒绝域名集的构建产物与上期差异，确认是否为非语义变更；若属预期，无需调整上游。

## Summary

total: +2163679 -2119446

## Per File

```

direct.json: +0 -0
global-domain.json: +3 -0
global-ip.json: +0 -0
reject-domain.json: +9056 -4824
reject-ip.json: +0 -0
direct.srs: +0 -0
global-domain.srs: +29249 -29160
global-ip.srs: +0 -0
reject-domain.srs: +2125371 -2085462
reject-ip.srs: +0 -0
```

## Rule Sets

| tag | rules | values | text-rm | sem-rm | excl-rm | skipped | src bytes | bin bytes | sources |
|---|---|---|---|---|---|---|---|---|---|
| direct | 1 | 24 | 0 | 0 | 0 |  | 847 | 333 | Direct.list(clash,ok,24/24) |
| global-domain | 1 | 4308 | 357 | 297 | 19 |  | 105628 | 29249 | Proxy.list(clash,ok,513/513); gfw.txt(host,ok,4484/4484) |
| global-ip | 1 | 18 | 357 | 297 | 19 |  | 563 | 155 | Proxy.list(clash,ok,513/513); gfw.txt(host,ok,4484/4484) |
| reject-domain | 1 | 253211 | 45366 | 109021 | 0 | unknown:9 | 8067552 | 2125371 | dns-filter.txt(host,ok,194878/194878); chinese-filter.txt(host,ok,6049/6049); AWAvenue-Ads-Rule-Surge.list(host,ok,981/981); domains.txt(host,ok,202953/202954); filter.list(qx,ok,2752/2760) |
| reject-ip | 1 | 29 | 45366 | 109021 | 0 | unknown:9 | 929 | 203 | dns-filter.txt(host,ok,194878/194878); chinese-filter.txt(host,ok,6049/6049); AWAvenue-Ads-Rule-Surge.list(host,ok,981/981); domains.txt(host,ok,202953/202954); filter.list(qx,ok,2752/2760) |

## Upstream Activity & Quality

### Per Rule Set (new vs previous)

| tag | values | text-rm | sem-rm | excl-rm | src bytes | bin bytes |
|---|---|---|---|---|---|---|
| direct | 24 (+0) | 0 (+0) | 0 (+0) | 0 (+0) | 847 (+0) | 333 (+0) |
| global-domain | 4308 (+3) | 357 (+0) | 297 (+0) | 19 (+0) | 105628 (+68) | 29249 (+89) |
| global-ip | 18 (+0) | 357 (+0) | 297 (+0) | 19 (+0) | 563 (+0) | 155 (+0) |
| reject-domain | 253211 (+4232) | 45366 (-821) | 109021 (+48) | 0 (+0) | 8067552 (+138137) | 2125371 (+39909) |
| reject-ip | 29 (+0) | 45366 (-821) | 109021 (+48) | 0 (+0) | 929 (+0) | 203 (+0) |

### Upstream Sources (activity & quality)

| rule set | source | fmt | status | lines | parsed | skip rate |
|---|---|---|---|---|---|---|
| direct | Direct.list | clash | ok | 24 | 24 | 0.0% |
| global-domain | Proxy.list | clash | ok | 513 | 513 | 0.0% |
| global-domain | gfw.txt | host | ok | 4484 | 4484 | 0.0% |
| global-ip | Proxy.list | clash | ok | 513 | 513 | 0.0% |
| global-ip | gfw.txt | host | ok | 4484 | 4484 | 0.0% |
| reject-domain | dns-filter.txt | host | ok | 194878 | 194878 | 0.0% |
| reject-domain | chinese-filter.txt | host | ok | 6049 | 6049 | 0.0% |
| reject-domain | AWAvenue-Ads-Rule-Surge.list | host | ok | 981 | 981 | 0.0% |
| reject-domain | domains.txt | host | ok | 202954 | 202953 | 0.0% |
| reject-domain | filter.list | qx | ok | 2760 | 2752 | 0.3% |
| reject-ip | dns-filter.txt | host | ok | 194878 | 194878 | 0.0% |
| reject-ip | chinese-filter.txt | host | ok | 6049 | 6049 | 0.0% |
| reject-ip | AWAvenue-Ads-Rule-Surge.list | host | ok | 981 | 981 | 0.0% |
| reject-ip | domains.txt | host | ok | 202954 | 202953 | 0.0% |
| reject-ip | filter.list | qx | ok | 2760 | 2752 | 0.3% |

## sing-box update check

- **update available**: pinned v1.14.0-beta.14, latest stable v1.14.6

> bump go.mod: `go get github.com/sagernet/sing-box@v1.14.6` and commit

<!--report:ewogICJnZW5lcmF0ZWRfYXQiOiAiMjAyNi0xMS0yOFQxNToyNToyMy45Njk0NzU1M1oiLAogICJzaW5nX2JveF92ZXJzaW9uIjogInYxLjE0LjAtYmV0YS4xNCIsCiAgInJ1bGVfc2V0cyI6IFsKICAgIHsKICAgICAgInRhZyI6ICJkaXJlY3QiLAogICAgICAicnVsZXMiOiAxLAogICAgICAidmFsdWVzIjogMjQsCiAgICAgICJ0ZXh0X3JlbW92ZWQiOiAwLAogICAgICAic2VtYW50aWNfcmVtb3ZlZCI6IDAsCiAgICAgICJleGNsdWRlX3JlbW92ZWQiOiAwLAogICAgICAic291cmNlX2J5dGVzIjogODQ3LAogICAgICAiYmluYXJ5X2J5dGVzIjogMzMzLAogICAgICAic291cmNlcyI6IFsKICAgICAgICB7CiAgICAgICAgICAibmFtZSI6ICJodHRwczovL3Jhdy5naXRodWJ1c2VyY29udGVudC5jb20vQ29ubmVyc0h1YS9SdWxlR28vbWFzdGVyL1N1cmdlL1J1bGVzZXQvRGlyZWN0Lmxpc3QiLAogICAgICAgICAgImZvcm1hdCI6ICJjbGFzaCIsCiAgICAgICAgICAib2siOiB0cnVlLAogICAgICAgICAgImxpbmVzIjogMjQsCiAgICAgICAgICAicGFyc2VkIjogMjQKICAgICAgICB9CiAgICAgIF0KICAgIH0sCiAgICB7CiAgICAgICJ0YWciOiAiZ2xvYmFsLWRvbWFpbiIsCiAgICAgICJydWxlcyI6IDEsCiAgICAgICJ2YWx1ZXMiOiA0MzA4LAogICAgICAidGV4dF9yZW1vdmVkIjogMzU3LAogICAgICAic2VtYW50aWNfcmVtb3ZlZCI6IDI5NywKICAgICAgImV4Y2x1ZGVfcmVtb3ZlZCI6IDE5LAogICAgICAic291cmNlX2J5dGVzIjogMTA1NjI4LAogICAgICAiYmluYXJ5X2J5dGVzIjogMjkyNDksCiAgICAgICJzb3VyY2VzIjogWwogICAgICAgIHsKICAgICAgICAgICJuYW1lIjogImh0dHBzOi8vcmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbS9Db25uZXJzSHVhL1J1bGVHby9tYXN0ZXIvU3VyZ2UvUnVsZXNldC9Qcm94eS5saXN0IiwKICAgICAgICAgICJmb3JtYXQiOiAiY2xhc2giLAogICAgICAgICAgIm9rIjogdHJ1ZSwKICAgICAgICAgICJsaW5lcyI6IDUxMywKICAgICAgICAgICJwYXJzZWQiOiA1MTMKICAgICAgICB9LAogICAgICAgIHsKICAgICAgICAgICJuYW1lIjogImh0dHBzOi8vcmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbS9Mb3lhbHNvbGRpZXIvc3VyZ2UtcnVsZXMvcmVsZWFzZS9nZncudHh0IiwKICAgICAgICAgICJmb3JtYXQiOiAiaG9zdCIsCiAgICAgICAgICAib2siOiB0cnVlLAogICAgICAgICAgImxpbmVzIjogNDQ4NCwKICAgICAgICAgICJwYXJzZWQiOiA0NDg0CiAgICAgICAgfQogICAgICBdCiAgICB9LAogICAgewogICAgICAidGFnIjogImdsb2JhbC1pcCIsCiAgICAgICJydWxlcyI6IDEsCiAgICAgICJ2YWx1ZXMiOiAxOCwKICAgICAgInRleHRfcmVtb3ZlZCI6IDM1NywKICAgICAgInNlbWFudGljX3JlbW92ZWQiOiAyOTcsCiAgICAgICJleGNsdWRlX3JlbW92ZWQiOiAxOSwKICAgICAgInNvdXJjZV9ieXRlcyI6IDU2MywKICAgICAgImJpbmFyeV9ieXRlcyI6IDE1NSwKICAgICAgInNvdXJjZXMiOiBbCiAgICAgICAgewogICAgICAgICAgIm5hbWUiOiAiaHR0cHM6Ly9yYXcuZ2l0aHVidXNlcmNvbnRlbnQuY29tL0Nvbm5lcnNIdWEvUnVsZUdvL21hc3Rlci9TdXJnZS9SdWxlc2V0L1Byb3h5Lmxpc3QiLAogICAgICAgICAgImZvcm1hdCI6ICJjbGFzaCIsCiAgICAgICAgICAib2siOiB0cnVlLAogICAgICAgICAgImxpbmVzIjogNTEzLAogICAgICAgICAgInBhcnNlZCI6IDUxMwogICAgICAgIH0sCiAgICAgICAgewogICAgICAgICAgIm5hbWUiOiAiaHR0cHM6Ly9yYXcuZ2l0aHVidXNlcmNvbnRlbnQuY29tL0xveWFsc29sZGllci9zdXJnZS1ydWxlcy9yZWxlYXNlL2dmdy50eHQiLAogICAgICAgICAgImZvcm1hdCI6ICJob3N0IiwKICAgICAgICAgICJvayI6IHRydWUsCiAgICAgICAgICAibGluZXMiOiA0NDg0LAogICAgICAgICAgInBhcnNlZCI6IDQ0ODQKICAgICAgICB9CiAgICAgIF0KICAgIH0sCiAgICB7CiAgICAgICJ0YWciOiAicmVqZWN0LWRvbWFpbiIsCiAgICAgICJydWxlcyI6IDEsCiAgICAgICJ2YWx1ZXMiOiAyNTMyMTEsCiAgICAgICJza2lwcGVkIjogewogICAgICAgICJ1bmtub3duIjogOQogICAgICB9LAogICAgICAidGV4dF9yZW1vdmVkIjogNDUzNjYsCiAgICAgICJzZW1hbnRpY19yZW1vdmVkIjogMTA5MDIxLAogICAgICAiZXhjbHVkZV9yZW1vdmVkIjogMCwKICAgICAgInNvdXJjZV9ieXRlcyI6IDgwNjc1NTIsCiAgICAgICJiaW5hcnlfYnl0ZXMiOiAyMTI1MzcxLAogICAgICAic291cmNlcyI6IFsKICAgICAgICB7CiAgICAgICAgICAibmFtZSI6ICJodHRwczovL3Jhdy5naXRodWJ1c2VyY29udGVudC5jb20vZ2Vla2RhZGEvc3VyZ2UtbGlzdC9tYXN0ZXIvZG9tYWluLXNldC9kbnMtZmlsdGVyLnR4dCIsCiAgICAgICAgICAiZm9ybWF0IjogImhvc3QiLAogICAgICAgICAgIm9rIjogdHJ1ZSwKICAgICAgICAgICJsaW5lcyI6IDE5NDg3OCwKICAgICAgICAgICJwYXJzZWQiOiAxOTQ4NzgKICAgICAgICB9LAogICAgICAgIHsKICAgICAgICAgICJuYW1lIjogImh0dHBzOi8vcmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbS9nZWVrZGFkYS9zdXJnZS1saXN0L21hc3Rlci9kb21haW4tc2V0L2NoaW5lc2UtZmlsdGVyLnR4dCIsCiAgICAgICAgICAiZm9ybWF0IjogImhvc3QiLAogICAgICAgICAgIm9rIjogdHJ1ZSwKICAgICAgICAgICJsaW5lcyI6IDYwNDksCiAgICAgICAgICAicGFyc2VkIjogNjA0OQogICAgICAgIH0sCiAgICAgICAgewogICAgICAgICAgIm5hbWUiOiAiaHR0cHM6Ly9yYXcuZ2l0aHVidXNlcmNvbnRlbnQuY29tL1RHLVR3aWxpZ2h0L0FXQXZlbnVlLUFkcy1SdWxlL21haW4vRmlsdGVycy9BV0F2ZW51ZS1BZHMtUnVsZS1TdXJnZS5saXN0IiwKICAgICAgICAgICJmb3JtYXQiOiAiaG9zdCIsCiAgICAgICAgICAib2siOiB0cnVlLAogICAgICAgICAgImxpbmVzIjogOTgxLAogICAgICAgICAgInBhcnNlZCI6IDk4MQogICAgICAgIH0sCiAgICAgICAgewogICAgICAgICAgIm5hbWUiOiAiaHR0cHM6Ly9yYXcuZ2l0aHVidXNlcmNvbnRlbnQuY29tL2JhZG1vanIvMUhvc3RzL21hc3Rlci9MaXRlL2RvbWFpbnMudHh0IiwKICAgICAgICAgICJmb3JtYXQiOiAiaG9zdCIsCiAgICAgICAgICAib2siOiB0cnVlLAogICAgICAgICAgImxpbmVzIjogMjAyOTU0LAogICAgICAgICAgInBhcnNlZCI6IDIwMjk1MywKICAgICAgICAgICJza2lwcGVkIjogewogICAgICAgICAgICAidW5rbm93biI6IDEKICAgICAgICAgIH0KICAgICAgICB9LAogICAgICAgIHsKICAgICAgICAgICJuYW1lIjogImh0dHBzOi8vcmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbS9mbXoyMDAvd29vbF9zY3JpcHRzL21haW4vUXVhbnR1bXVsdFgvZmlsdGVyL2ZpbHRlci5saXN0IiwKICAgICAgICAgICJmb3JtYXQiOiAicXgiLAogICAgICAgICAgIm9rIjogdHJ1ZSwKICAgICAgICAgICJsaW5lcyI6IDI3NjAsCiAgICAgICAgICAicGFyc2VkIjogMjc1MiwKICAgICAgICAgICJza2lwcGVkIjogewogICAgICAgICAgICAidW5rbm93biI6IDgKICAgICAgICAgIH0KICAgICAgICB9CiAgICAgIF0KICAgIH0sCiAgICB7CiAgICAgICJ0YWciOiAicmVqZWN0LWlwIiwKICAgICAgInJ1bGVzIjogMSwKICAgICAgInZhbHVlcyI6IDI5LAogICAgICAic2tpcHBlZCI6IHsKICAgICAgICAidW5rbm93biI6IDkKICAgICAgfSwKICAgICAgInRleHRfcmVtb3ZlZCI6IDQ1MzY2LAogICAgICAic2VtYW50aWNfcmVtb3ZlZCI6IDEwOTAyMSwKICAgICAgImV4Y2x1ZGVfcmVtb3ZlZCI6IDAsCiAgICAgICJzb3VyY2VfYnl0ZXMiOiA5MjksCiAgICAgICJiaW5hcnlfYnl0ZXMiOiAyMDMsCiAgICAgICJzb3VyY2VzIjogWwogICAgICAgIHsKICAgICAgICAgICJuYW1lIjogImh0dHBzOi8vcmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbS9nZWVrZGFkYS9zdXJnZS1saXN0L21hc3Rlci9kb21haW4tc2V0L2Rucy1maWx0ZXIudHh0IiwKICAgICAgICAgICJmb3JtYXQiOiAiaG9zdCIsCiAgICAgICAgICAib2siOiB0cnVlLAogICAgICAgICAgImxpbmVzIjogMTk0ODc4LAogICAgICAgICAgInBhcnNlZCI6IDE5NDg3OAogICAgICAgIH0sCiAgICAgICAgewogICAgICAgICAgIm5hbWUiOiAiaHR0cHM6Ly9yYXcuZ2l0aHVidXNlcmNvbnRlbnQuY29tL2dlZWtkYWRhL3N1cmdlLWxpc3QvbWFzdGVyL2RvbWFpbi1zZXQvY2hpbmVzZS1maWx0ZXIudHh0IiwKICAgICAgICAgICJmb3JtYXQiOiAiaG9zdCIsCiAgICAgICAgICAib2siOiB0cnVlLAogICAgICAgICAgImxpbmVzIjogNjA0OSwKICAgICAgICAgICJwYXJzZWQiOiA2MDQ5CiAgICAgICAgfSwKICAgICAgICB7CiAgICAgICAgICAibmFtZSI6ICJodHRwczovL3Jhdy5naXRodWJ1c2VyY29udGVudC5jb20vVEctVHdpbGlnaHQvQVdBdmVudWUtQWRzLVJ1bGUvbWFpbi9GaWx0ZXJzL0FXQXZlbnVlLUFkcy1SdWxlLVN1cmdlLmxpc3QiLAogICAgICAgICAgImZvcm1hdCI6ICJob3N0IiwKICAgICAgICAgICJvayI6IHRydWUsCiAgICAgICAgICAibGluZXMiOiA5ODEsCiAgICAgICAgICAicGFyc2VkIjogOTgxCiAgICAgICAgfSwKICAgICAgICB7CiAgICAgICAgICAibmFtZSI6ICJodHRwczovL3Jhdy5naXRodWJ1c2VyY29udGVudC5jb20vYmFkbW9qci8xSG9zdHMvbWFzdGVyL0xpdGUvZG9tYWlucy50eHQiLAogICAgICAgICAgImZvcm1hdCI6ICJob3N0IiwKICAgICAgICAgICJvayI6IHRydWUsCiAgICAgICAgICAibGluZXMiOiAyMDI5NTQsCiAgICAgICAgICAicGFyc2VkIjogMjAyOTUzLAogICAgICAgICAgInNraXBwZWQiOiB7CiAgICAgICAgICAgICJ1bmtub3duIjogMQogICAgICAgICAgfQogICAgICAgIH0sCiAgICAgICAgewogICAgICAgICAgIm5hbWUiOiAiaHR0cHM6Ly9yYXcuZ2l0aHVidXNlcmNvbnRlbnQuY29tL2ZtejIwMC93b29sX3NjcmlwdHMvbWFpbi9RdWFudHVtdWx0WC9maWx0ZXIvZmlsdGVyLmxpc3QiLAogICAgICAgICAgImZvcm1hdCI6ICJxeCIsCiAgICAgICAgICAib2siOiB0cnVlLAogICAgICAgICAgImxpbmVzIjogMjc2MCwKICAgICAgICAgICJwYXJzZWQiOiAyNzUyLAogICAgICAgICAgInNraXBwZWQiOiB7CiAgICAgICAgICAgICJ1bmtub3duIjogOAogICAgICAgICAgfQogICAgICAgIH0KICAgICAgXQogICAgfQogIF0KfQ==-->