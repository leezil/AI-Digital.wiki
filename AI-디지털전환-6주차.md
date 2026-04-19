# 실습 1: Claude 시작하기와 첫 대화
<img width="674" height="700" alt="image" src="https://github.com/user-attachments/assets/8d075b58-31a8-4c52-bd91-d3d654e88c6c" />

# 실습 2: 긴 문서 완벽하게 요약하기
<img width="621" height="427" alt="image" src="https://github.com/user-attachments/assets/3ceee430-772f-43d1-b1df-0f6f62bc00ad" />
<img width="573" height="700" alt="image" src="https://github.com/user-attachments/assets/90fc5fb8-42c0-4ed1-84d9-98a7d4c6acc1" />

# 실습 2 심화: 문서 기반 심층 질의응답
<img width="669" height="642" alt="image" src="https://github.com/user-attachments/assets/a5be6261-b8cf-4bd5-82f9-3efdae4055b0" />
<img width="618" height="591" alt="image" src="https://github.com/user-attachments/assets/c8892f05-1d8a-48fe-813f-892fb6617436" />
<img width="537" height="574" alt="image" src="https://github.com/user-attachments/assets/f2f3d21c-37bd-4c89-8f0b-66946cf96ef4" />
<img width="652" height="708" alt="image" src="https://github.com/user-attachments/assets/c0b5b76f-ca41-4e72-86a2-ab973b020ec7" />

# 실습 3: 조건이 부여된 복잡한 코드 생성 
질문 : 
Python으로 할 일 관리 프로그램(To-Do List) 만들기
필수 기능 - 할 일 추가, 목록 보기, 완료 표시, 삭제, Json파일 저장 및 불러오기
코드 작성조건 - 함수로 모듈화 및 예외 처리 포함, 초보자도 이해할 수 있는 상세한 주석, 사용자 친화적인 메뉴 인터페이스

답변 : 
```Python
"""
할 일 관리 프로그램 (To-Do List Manager)
작성자: Claude
기능: 할 일 추가, 조회, 완료 표시, 삭제, JSON 저장/불러오기
"""
 
import json
import os
from datetime import datetime
 
 
# ============== 파일 관리 함수 ==============
 
def load_todos(filename="todos.json"):
    """
    JSON 파일에서 할 일 목록을 불러오는 함수
    
    Args:
        filename (str): 불러올 JSON 파일 이름
    
    Returns:
        list: 할 일 목록 (딕셔너리 리스트)
    """
    try:
        # 파일이 존재하는지 확인
        if os.path.exists(filename):
            # 파일 열기 (읽기 모드, UTF-8 인코딩)
            with open(filename, 'r', encoding='utf-8') as file:
                todos = json.load(file)  # JSON 데이터를 Python 리스트로 변환
                print(f"✓ {len(todos)}개의 할 일을 불러왔습니다.")
                return todos
        else:
            # 파일이 없으면 빈 리스트 반환
            print("✓ 새로운 할 일 목록을 시작합니다.")
            return []
    
    except json.JSONDecodeError:
        # JSON 형식이 잘못된 경우
        print("⚠ 파일 형식이 올바르지 않습니다. 새로 시작합니다.")
        return []
    
    except Exception as e:
        # 그 외 예상치 못한 오류
        print(f"⚠ 오류 발생: {e}")
        return []
 
 
def save_todos(todos, filename="todos.json"):
    """
    할 일 목록을 JSON 파일로 저장하는 함수
    
    Args:
        todos (list): 저장할 할 일 목록
        filename (str): 저장할 JSON 파일 이름
    
    Returns:
        bool: 저장 성공 여부
    """
    try:
        # 파일 열기 (쓰기 모드, UTF-8 인코딩)
        with open(filename, 'w', encoding='utf-8') as file:
            # Python 리스트를 JSON 형식으로 저장
            # ensure_ascii=False: 한글이 깨지지 않도록 설정
            # indent=2: 보기 좋게 들여쓰기
            json.dump(todos, file, ensure_ascii=False, indent=2)
        
        print("✓ 저장되었습니다.")
        return True
    
    except Exception as e:
        print(f"⚠ 저장 실패: {e}")
        return False
 
 
# ============== 할 일 관리 함수 ==============
 
def add_todo(todos):
    """
    새로운 할 일을 추가하는 함수
    
    Args:
        todos (list): 현재 할 일 목록
    """
    print("\n" + "="*50)
    print("📝 할 일 추가")
    print("="*50)
    
    # 사용자로부터 할 일 내용 입력받기
    task = input("할 일을 입력하세요: ").strip()
    
    # 입력값 검증 (빈 문자열 체크)
    if not task:
        print("⚠ 할 일을 입력해주세요.")
        return
    
    # 새로운 할 일 생성 (딕셔너리 형태)
    new_todo = {
        "id": len(todos) + 1,  # 고유 ID (현재 목록 개수 + 1)
        "task": task,           # 할 일 내용
        "completed": False,     # 완료 여부 (기본값: False)
        "created_at": datetime.now().strftime("%Y-%m-%d %H:%M:%S")  # 생성 시간
    }
    
    # 목록에 추가
    todos.append(new_todo)
    print(f"✓ '{task}'가 추가되었습니다.")
 
 
def view_todos(todos):
    """
    할 일 목록을 보기 좋게 출력하는 함수
    
    Args:
        todos (list): 현재 할 일 목록
    """
    print("\n" + "="*50)
    print("📋 할 일 목록")
    print("="*50)
    
    # 목록이 비어있는지 확인
    if not todos:
        print("등록된 할 일이 없습니다.")
        return
    
    # 각 할 일 출력
    for todo in todos:
        # 완료 여부에 따라 다른 표시
        status = "✓" if todo["completed"] else "○"
        
        # 완료된 항목은 취소선 효과 (시각적으로 구분)
        if todo["completed"]:
            print(f"{status} [{todo['id']}] {todo['task']} (완료됨)")
        else:
            print(f"{status} [{todo['id']}] {todo['task']}")
    
    print(f"\n총 {len(todos)}개 (완료: {sum(1 for t in todos if t['completed'])}개)")
 
 
def complete_todo(todos):
    """
    할 일을 완료 처리하는 함수
    
    Args:
        todos (list): 현재 할 일 목록
    """
    print("\n" + "="*50)
    print("✅ 완료 표시")
    print("="*50)
    
    # 목록이 비어있는지 확인
    if not todos:
        print("등록된 할 일이 없습니다.")
        return
    
    # 미완료 항목만 표시
    incomplete_todos = [t for t in todos if not t["completed"]]
    
    if not incomplete_todos:
        print("완료할 할 일이 없습니다. 모두 완료했습니다! 🎉")
        return
    
    print("미완료 항목:")
    for todo in incomplete_todos:
        print(f"  [{todo['id']}] {todo['task']}")
    
    # 완료 처리할 할 일 ID 입력받기
    try:
        todo_id = int(input("\n완료 처리할 번호를 입력하세요: "))
        
        # 해당 ID의 할 일 찾기
        for todo in todos:
            if todo["id"] == todo_id:
                if todo["completed"]:
                    print("⚠ 이미 완료된 항목입니다.")
                else:
                    todo["completed"] = True
                    todo["completed_at"] = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
                    print(f"✓ '{todo['task']}'를 완료 처리했습니다!")
                return
        
        # ID를 찾지 못한 경우
        print("⚠ 해당 번호의 할 일이 없습니다.")
    
    except ValueError:
        print("⚠ 올바른 숫자를 입력해주세요.")
 
 
def delete_todo(todos):
    """
    할 일을 삭제하는 함수
    
    Args:
        todos (list): 현재 할 일 목록
    """
    print("\n" + "="*50)
    print("🗑️  할 일 삭제")
    print("="*50)
    
    # 목록이 비어있는지 확인
    if not todos:
        print("삭제할 할 일이 없습니다.")
        return
    
    # 현재 목록 표시
    view_todos(todos)
    
    # 삭제할 할 일 ID 입력받기
    try:
        todo_id = int(input("\n삭제할 번호를 입력하세요: "))
        
        # 해당 ID의 할 일 찾기 및 삭제
        for i, todo in enumerate(todos):
            if todo["id"] == todo_id:
                # 삭제 확인
                confirm = input(f"'{todo['task']}'를 삭제하시겠습니까? (y/n): ").lower()
                
                if confirm == 'y':
                    deleted_task = todos.pop(i)  # 리스트에서 제거
                    print(f"✓ '{deleted_task['task']}'가 삭제되었습니다.")
                else:
                    print("✓ 삭제가 취소되었습니다.")
                return
        
        # ID를 찾지 못한 경우
        print("⚠ 해당 번호의 할 일이 없습니다.")
    
    except ValueError:
        print("⚠ 올바른 숫자를 입력해주세요.")
 
 
# ============== 메뉴 관리 함수 ==============
 
def show_menu():
    """
    메인 메뉴를 표시하는 함수
    """
    print("\n" + "="*50)
    print("📌 할 일 관리 프로그램")
    print("="*50)
    print("1. 할 일 추가")
    print("2. 할 일 목록 보기")
    print("3. 할 일 완료 표시")
    print("4. 할 일 삭제")
    print("5. 저장하고 종료")
    print("6. 저장하지 않고 종료")
    print("="*50)
 
 
def main():
    """
    프로그램의 메인 실행 함수
    """
    print("\n" + "🎯 할 일 관리 프로그램을 시작합니다!")
    print("="*50)
    
    # JSON 파일에서 할 일 목록 불러오기
    todos = load_todos()
    
    # 메인 루프
    while True:
        show_menu()
        
        # 사용자 선택 입력받기
        choice = input("메뉴를 선택하세요 (1-6): ").strip()
        
        # 선택에 따라 해당 기능 실행
        if choice == '1':
            add_todo(todos)
        
        elif choice == '2':
            view_todos(todos)
        
        elif choice == '3':
            complete_todo(todos)
        
        elif choice == '4':
            delete_todo(todos)
        
        elif choice == '5':
            # 저장하고 종료
            save_todos(todos)
            print("\n👋 프로그램을 종료합니다. 수고하셨습니다!")
            break
        
        elif choice == '6':
            # 저장하지 않고 종료
            confirm = input("⚠ 저장하지 않고 종료하시겠습니까? (y/n): ").lower()
            if confirm == 'y':
                print("\n👋 프로그램을 종료합니다.")
                break
            else:
                print("✓ 계속 진행합니다.")
        
        else:
            print("⚠ 1-6 사이의 숫자를 입력해주세요.")
        
        # 계속하려면 엔터 (가독성을 위한 일시 정지)
        input("\n계속하려면 Enter를 누르세요...")
 
 
# ============== 프로그램 시작 ==============
 
if __name__ == "__main__":
    # 이 파일이 직접 실행될 때만 main() 함수 호출
    # 다른 파일에서 import될 때는 실행되지 않음
    try:
        main()
    except KeyboardInterrupt:
        # Ctrl+C로 강제 종료 시
        print("\n\n⚠ 프로그램이 중단되었습니다.")
    except Exception as e:
        # 예상치 못한 오류 발생 시
        print(f"\n⚠ 예상치 못한 오류가 발생했습니다: {e}")
```

