# Techlab4_Week06_Team1 — 컴포넌트 계층, PIE, 직렬화, 포스트 프로세스

> 크래프톤 정글 게임테크랩 4기 · 6주차 (2026-10-01 ~ 2026-10-08) · 1팀
> 이전 주차 엔진을 옮겨와서 시작했습니다 (`Week06 프로젝트 초기 이관`).

## 개요

에디터에서 액터에 컴포넌트를 붙이고 계층을 만든 뒤, 그 상태를 복제해 바로 플레이하는 **PIE(Play In Editor)**를 구현했습니다.
PIE 월드 복제를 위해 직렬화를 Archive 기반으로 다시 짰고, 팀은 안개·FXAA·깊이 보기 같은 화면 효과를 추가했습니다.

## 팀

`SeokwonPark`(박석원), `권혜원`, `SeongminHwang`, `jeongjun`

## 주요 기능

- 컴포넌트 추가·삭제, `DefaultSceneRoot`, 컴포넌트 계층과 그 직렬화
- PIE: 에디터 월드를 복제해 실행
- Archive 기반 직렬화 (`Archive`, `StructuredArchive`, 바이너리 포맷터)
- Exponential Height Fog, FXAA, 깊이 보기
- `MovementComponent`, Fireball 액터와 포인트 라이트

## 내가 맡은 부분

- **프로젝트 이관**: 6주차 프로젝트 초기 이관
- **PIE**: PIE 실행, 뷰포트 PIE 기능 보강
- **직렬화**: PIE용 직렬화 기반 — `Archive`, `StructuredArchive`, `ArchiveFormatter`(바이너리) — 와 엔진 직렬화 방식 교체
- **에디터**: 액터 추가, 에디터 UI 개선

## 구조

```mermaid
sequenceDiagram
    participant Ed as Editor World
    participant Ar as FArchive (Binary)
    participant PIE as PIE World
    Ed->>Ar: Serialize(Actors, Components)
    Ar->>PIE: Deserialize → 새 월드 생성
    PIE->>PIE: BeginPlay / Tick
    PIE-->>Ed: Stop → PIE 월드 파괴, 에디터 월드는 그대로
```

## 빌드 및 실행

1. 서브모듈을 받습니다: `git submodule update --init --recursive`
2. `SlnGenerator.bat`으로 `Hitori.slnx`를 생성합니다.
3. Visual Studio 2022에서 `x64`로 빌드하고 에디터를 실행합니다.

## 저장소 이력

이전: [Week05](https://github.com/Seokwon-Park/Techlab4_Week05_Team5) · 다음: [Week07](https://github.com/Seokwon-Park/Techlab4_Week07_Team1)
