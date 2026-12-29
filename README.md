# meterengine-deploy

[moonino/meterengine](https://github.com/moonino/meterengine)의 backend를 노트북의 Kubernetes(kind) 클러스터에 어떤 판으로 몇 대 띄울지 적는 저장소다. 클러스터의 Argo CD가 이 저장소를 지켜보다가 클러스터를 여기 적힌 내용과 같게 맞춘다.

- 양식(헬름 차트)은 이 저장소에 두지 않는다. `moonino/meterengine`의 `transition` 브랜치 `deploy/kubernetes/chart`에 있다. 여기에는 그 양식에 넣을 값만 둔다.
- 비밀 값은 두지 않는다. 비밀번호는 클러스터 안의 Secret에 있다.

| 경로 | 내용 |
| --- | --- |
| `meterengine/values.yaml` | 올릴 판(이미지 태그)과 역할별 대수 |

## 새 판 올리기

1. `moonino/meterengine`에서 올릴 커밋의 이미지를 만들어 노드에 싣는다(`deploy/kubernetes/scripts/build-image.sh <커밋>`). 이미지 저장소가 없어 미리 실어야 한다.
2. `meterengine/values.yaml`의 `image.tag`를 그 커밋으로 바꿔 커밋하고 push한다.
3. Argo CD가 3분 안에 알아채고 파드를 한 대씩 새 판으로 바꾼다.

되돌릴 때는 앞의 커밋으로 되돌려(`git revert`) push한다.
