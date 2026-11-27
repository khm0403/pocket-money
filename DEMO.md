# 시연 명령어

## 0. 깨끗한 상태로 시작

```console
$ rm -rf data export.csv import.csv
$ python3 -m budget_app --help
$ python3 -m budget_app search --help
```

## 1. 카테고리 목록 · 추가

```console
$ python3 -m budget_app category list
$ python3 -m budget_app category add
```

## 2. 거래 추가 + 잘못된 입력 처리

```console
$ python3 -m budget_app add
```

## 3. 목록 (최신순)

```console
$ python3 -m budget_app list --limit 3
```

## 4. 검색

```console
$ python3 -m budget_app search --category food
$ python3 -m budget_app search --from 2024-01-10 --to 2024-01-15 --type expense
$ python3 -m budget_app search --q 월세
$ python3 -m budget_app search --tag meal
```

## 5. 예산 + 월별 요약

```console
$ python3 -m budget_app budget set --month 2024-01 --amount 500000
$ python3 -m budget_app summary --month 2024-01 --top 3
$ python3 -m budget_app budget set --month 2024-01 --amount 200000
$ python3 -m budget_app summary --month 2024-01
$ python3 -m budget_app summary --month 2024-05
```

## 6. 수정 + 삭제

```console
$ python3 -m budget_app update --id TX-000004 --amount 25000 --memo "버스 왕복"
$ python3 -m budget_app delete --id TX-000005
$ python3 -m budget_app delete --id TX-000005
```

## 7. 사용 중인 카테고리 삭제

```console
$ python3 -m budget_app category remove
$ python3 -m budget_app category remove
```

## 8. CSV 내보내기 · 가져오기

```console
$ python3 -m budget_app export --out export.csv --month 2024-01
$ cat export.csv
$ python3 -m budget_app export --out x.csv
$ printf 'date,type,category,amount,memo,tags\n2024-02-01,expense,food,8000,간식,\n2024-02-03,income,salary,3000000,2월 월급,\n2024-02-05,expense,hobby,12000,영화,\n2024-02-30,expense,food,1000,잘못된날짜,\n' > import.csv
$ python3 -m budget_app import --from import.csv
```

## 9. 재실행 후 데이터 유지

```console
$ python3 -m budget_app list
$ ls data
$ cat data/transactions.jsonl
```

## 10. 오류 메시지 + 종료 코드

```console
$ python3 -m budget_app list --limit 1
$ echo $?
$ python3 -m budget_app list --limit 0
$ echo $?
$ python3 -m budget_app summary
$ echo $?
```
