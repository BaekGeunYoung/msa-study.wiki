# Auth

## POST /auth/register

### 설명

회원가입

### body

```
{
  username: string
  password: string
  firstName: string
  lastName: string
}
```

## POST /auth/login

### 설명

로그인

### body

```
{
  username: string
  password: string
}
```

# Diet

## GET /diet

### 설명

존재하는 음식 목록 조회, 키워드로 필터링

### parameter

- q: string (검색어)

## POST /diet/histories

### 설명

식단 기록

### body

```
{
  foodId: Long,
  date: LocalDate
}
```

## GET /diet/histories

### 설명

식단 기록 조회

### parameter

- period: Int (개월)

## GET /diet/today

### 설명

당일의 식단 기록 조회

# Exercise

## Get /exercise

### 설명

부위별 운동 목록 조회

### parameter

- part: string (운동부위 enum)

## Get /exercise/{id}

### 설명

id로 운동 조회

## POST /exercise/histories

### 설명

운동 기록

### body

```
{
  exerciseId: Long,
  set: Int,
  rep: Int,
  weight: Int,
  date: LocalDate
}
```

## GET /exercise/histories

### 설명

운동 기록 조회

### parameter

- period: Int (개월)
- part: string (운동 부위 enum)

## GET /exercise/today

### 설명

당일의 운동 기록 조회

# statistics

## GET /statistics/exercise

### 설명

운동 기록에 대한 통계 자료 조회

### parameter

- period: Int (개월)
- part: string (운동 부위 enum)

## GET /statistics/diet

### 설명

식단 기록에 대한 통계 자료 조회

### parameter

- option: string (CAL/C/P/F)
- period: Int (개월)