# Contrabass API Test — Postman Collection (v2.0)

OpenStack CMP(Contrabass) 회귀 테스트용 Postman 컬렉션입니다.  
포트폴리오용으로 **도메인·프로젝트 ID·Cookie 등 민감 값은 제거**한 상태입니다.

## Files

| File | Description |
|------|-------------|
| `Contrabass_v2.0.postman_collection.json` | Collection (~140 requests, 4 scenarios + teardown) |
| `Contrabass_v2.0.postman_environment.json` | Environment template |

## Import

1. Postman → **Import** → 두 JSON 파일 선택  
2. Environment에서 `domain`, `projectid`, `cookie`, `imageid`, `providerid` 등을 본인 테스트 환경 값으로 설정  
3. Collection **Contrabass_v2.0** 선택 후 폴더 단위 Run

## Scenarios

| Folder | Focus |
|--------|--------|
| 시나리오1번 | Prerequisites: network, flavor, volume type, instances (DHCP / static IP) |
| 시나리오 2번 | Migration, snapshots, volume backup/restore |
| 시나리오3번 | Shared volume, server groups, multi-instance |
| 시나리오4번 | LB, router, nginx instances |
| 자원삭제 | Teardown (reverse dependency) |

## Evolution → Bash automation

This collection was the **v1** manual workflow. It was later migrated to a Bash-based toolkit:

- **Repo:** [junehapark11/okestro-auto](https://github.com/junehapark11/okestro-auto) (branch `juneha-portfolio`)
- **Changes:** menu-driven runs, `ids.env` ID chaining, automatic token refresh, Contrabass / BF / Ceph modules

## Security

- Do not commit real cookies or internal URLs to public repos.  
- Use Postman environment **secret** type for `cookie` locally.
