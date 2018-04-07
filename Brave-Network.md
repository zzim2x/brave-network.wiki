# Brave Network

독립적인 **stellar** 네트워크. decentralized 하게 보이면서 centralized 같이 보이는 이유는 뭘까


## 준비

필요한 validator 노드 숫자 만큼 아래 명령을 실행합니다.

```shell
stellar-core --genseed
stellar-core --convertid <genseed OUTPUT>
```

위 아웃풋을 토대로 **core.env** 환경변수를 세팅해줍니다. `NODE_SEED`, `NODE_NAMES` 값에 주입

## 실행

```shell

git clone https://github.com/zzim2x/brave-network.git
cd brave-network/brave/docker-compose

docker-compose up
```

## 구동 결과

https://gist.github.com/zzim2x/8262d107bc0f6f110bbc94151d09f89e

## stellar-core/history 모듈 살펴봐야 할 듯.

TODO:

## transaction 은 어떻게 하나. 살펴 볼 필요가 있겠음.

TODO: 

## 제거

미리 생성했던 named volume 까지 제거

```shell
docker-compose down -v
```
