# 코드 리뷰 리포트 (`src/auth.py`)

## [높음] 미사용 import - line 3 (`import json`) ✓
## [높음] 하드코딩된 비밀번호/API키 - line 7 (`SECRET_KEY`), line 8 (`DB_PASSWORD`), lines 11-12 (`users` 딕셔너리) ✓
## [높음] print 디버그 코드 - line 22 (`login()` 내 `print(result)`) ✓
## [중간] 중복 코드 - lines 37-46 (`get_user_info()`), lines 51-60 (`get_admin_info()`)에서 `data` 딕셔너리 초기화 로직 중복 (8개 필드 반복 할당)
## [낮음] 주석 없는 복잡한 로직 - lines 28-29 (`validate_email()` 정규식 검증 로직), lines 74-75 (`generate_token()` 토큰 생성 및 슬라이싱 로직)
## [낮음] 변수명 명확성 부족 - line 37, 51 (`data`), line 63 (`old_pw`, `new_pw`), line 74 (`raw`)
