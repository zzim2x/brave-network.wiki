# Brave Network

독립적인 **stellar** 네트워크. decentralized 같으면서 centralized 느낌으로 보이는 이유는 뭘까


## 준비

필요한 validator 노드 숫자 만큼 아래 명령을 실행합니다.

```shell
go get github.com/zzim2x/brave-network
cd $GOPATH/src/github.com/zzim2x/brave-network/cli
make dep brave

bin/brave keypair generate
bin/brave keypair parse --seed=<SEED>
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

## fund

```
$ bin/brave transaction fund --seed <SEED> --address <ADDRESS> --amount 1000
```

## balance

```
$ bin/brave account balance --alias root
My account address: GBADF6QQKKMM7A5N26VXJQGBYTXPWMURJVUXZ4VEHIROJJS2Q22ONK3E
type: native balance: 99999987137.9989300
```


## 제거

미리 생성했던 named volume 까지 제거

```shell
docker-compose down -v
```
