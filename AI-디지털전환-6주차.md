---

<details>
<summary>📘 실습 1: Claude 시작하기와 첫 대화</summary>

<br>

<div align="center">
<img width="674" height="700" alt="image" src="https://github.com/user-attachments/assets/8d075b58-31a8-4c52-bd91-d3d654e88c6c" />
</div>

</details>

---

<details>
<summary>📘 실습 2: 긴 문서 완벽하게 요약하기</summary>

<br>

<div align="center">
<img width="621" height="427" alt="image" src="https://github.com/user-attachments/assets/3ceee430-772f-43d1-b1df-0f6f62bc00ad" />
</div>

<br>

<div align="center">
<img width="573" height="700" alt="image" src="https://github.com/user-attachments/assets/90fc5fb8-42c0-4ed1-84d9-98a7d4c6acc1" />
</div>

</details>

---

<details>
<summary>📘 실습 2 심화: 문서 기반 심층 질의응답</summary>

<br>

<div align="center">
<img width="669" height="642" alt="image" src="https://github.com/user-attachments/assets/a5be6261-b8cf-4bd5-82f9-3efdae4055b0" />
</div>

<br>

<div align="center">
<img width="618" height="591" alt="image" src="https://github.com/user-attachments/assets/c8892f05-1d8a-48fe-813f-892fb6617436" />
</div>

<br>

<div align="center">
<img width="537" height="574" alt="image" src="https://github.com/user-attachments/assets/f2f3d21c-37bd-4c89-8f0b-66946cf96ef4" />
</div>

<br>

<div align="center">
<img width="652" height="708" alt="image" src="https://github.com/user-attachments/assets/c0b5b76f-ca41-4e72-86a2-ab973b020ec7" />
</div>

</details>

---

<details>
<summary>📘 실습 3: 조건이 부여된 복잡한 코드 생성</summary>

<br>

질문 :  
Python으로 할 일 관리 프로그램(To-Do List) 만들기  
필수 기능 - 할 일 추가, 목록 보기, 완료 표시, 삭제, Json파일 저장 및 불러오기  
코드 작성조건 - 함수로 모듈화 및 예외 처리 포함, 초보자도 이해할 수 있는 상세한 주석, 사용자 친화적인 메뉴 인터페이스  

답변 :

```python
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

</details>

---

<details>
<summary>📘 실습 3 심화: 시니어 개발자 수준의 코드 리뷰</summary>

<br>

```python
"""
할 일 관리 프로그램 (To-Do List Manager) - OOP 버전
작성자: Claude
설계: 객체지향 프로그래밍 (Object-Oriented Programming)
"""
 
import json
import os
from datetime import datetime
from typing import List, Dict, Optional
 
 
# ============== Todo 클래스 (할 일 항목) ==============
 
class Todo:
    """
    개별 할 일 항목을 나타내는 클래스
    
    역할:
    - 할 일 하나의 데이터와 상태를 관리
    - 할 일의 속성(ID, 내용, 완료 여부 등)을 캡슐화
    - 할 일 관련 동작(완료 처리, 딕셔너리 변환 등)을 메서드로 제공
    """
    
    def __init__(self, task: str, todo_id: int):
        """
        Todo 객체 초기화
        
        Args:
            task (str): 할 일 내용
            todo_id (int): 할 일 고유 ID
        """
        self.id = todo_id
        self.task = task
        self.completed = False
        self.created_at = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        self.completed_at = None
    
    def mark_completed(self) -> bool:
        """
        할 일을 완료 상태로 변경
        
        Returns:
            bool: 완료 처리 성공 여부
        """
        if self.completed:
            return False  # 이미 완료됨
        
        self.completed = True
        self.completed_at = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        return True
    
    def to_dict(self) -> Dict:
        """
        Todo 객체를 딕셔너리로 변환 (JSON 저장용)
        
        Returns:
            dict: 할 일 정보를 담은 딕셔너리
        """
        data = {
            "id": self.id,
            "task": self.task,
            "completed": self.completed,
            "created_at": self.created_at
        }
        
        if self.completed_at:
            data["completed_at"] = self.completed_at
        
        return data
    
    @classmethod
    def from_dict(cls, data: Dict) -> 'Todo':
        """
        딕셔너리에서 Todo 객체 생성 (JSON 로드용)
        
        Args:
            data (dict): 할 일 정보를 담은 딕셔너리
        
        Returns:
            Todo: 생성된 Todo 객체
        """
        todo = cls(data["task"], data["id"])
        todo.completed = data["completed"]
        todo.created_at = data["created_at"]
        todo.completed_at = data.get("completed_at")
        return todo
    
    def __str__(self) -> str:
        """
        Todo 객체를 문자열로 표현 (출력용)
        
        Returns:
            str: 할 일 정보 문자열
        """
        status = "✓" if self.completed else "○"
        suffix = " (완료됨)" if self.completed else ""
        return f"{status} [{self.id}] {self.task}{suffix}"
 
 
# ============== TodoManager 클래스 (할 일 관리자) ==============
 
class TodoManager:
    """
    할 일 목록 전체를 관리하는 클래스
    
    역할:
    - 여러 개의 Todo 객체를 리스트로 관리
    - CRUD 작업 (Create, Read, Update, Delete) 제공
    - 비즈니스 로직 처리 (추가, 삭제, 완료, 통계 등)
    """
    
    def __init__(self):
        """TodoManager 초기화"""
        self.todos: List[Todo] = []
        self._next_id = 1
    
    def add_todo(self, task: str) -> Optional[Todo]:
        """
        새로운 할 일 추가
        
        Args:
            task (str): 할 일 내용
        
        Returns:
            Todo: 생성된 Todo 객체 (실패 시 None)
        """
        if not task.strip():
            return None
        
        new_todo = Todo(task.strip(), self._next_id)
        self.todos.append(new_todo)
        self._next_id += 1
        return new_todo
    
    def get_all_todos(self) -> List[Todo]:
        """
        모든 할 일 목록 반환
        
        Returns:
            list: 전체 Todo 객체 리스트
        """
        return self.todos
    
    def get_incomplete_todos(self) -> List[Todo]:
        """
        미완료 할 일 목록만 반환
        
        Returns:
            list: 미완료 Todo 객체 리스트
        """
        return [todo for todo in self.todos if not todo.completed]
    
    def get_completed_todos(self) -> List[Todo]:
        """
        완료된 할 일 목록만 반환
        
        Returns:
            list: 완료된 Todo 객체 리스트
        """
        return [todo for todo in self.todos if todo.completed]
    
    def find_todo_by_id(self, todo_id: int) -> Optional[Todo]:
        """
        ID로 할 일 찾기
        
        Args:
            todo_id (int): 찾을 할 일의 ID
        
        Returns:
            Todo: 찾은 Todo 객체 (없으면 None)
        """
        for todo in self.todos:
            if todo.id == todo_id:
                return todo
        return None
    
    def complete_todo(self, todo_id: int) -> bool:
        """
        할 일을 완료 처리
        
        Args:
            todo_id (int): 완료 처리할 할 일 ID
        
        Returns:
            bool: 완료 처리 성공 여부
        """
        todo = self.find_todo_by_id(todo_id)
        if todo:
            return todo.mark_completed()
        return False
    
    def delete_todo(self, todo_id: int) -> Optional[Todo]:
        """
        할 일 삭제
        
        Args:
            todo_id (int): 삭제할 할 일 ID
        
        Returns:
            Todo: 삭제된 Todo 객체 (실패 시 None)
        """
        todo = self.find_todo_by_id(todo_id)
        if todo:
            self.todos.remove(todo)
            return todo
        return None
    
    def get_statistics(self) -> Dict[str, int]:
        """
        할 일 통계 정보 반환
        
        Returns:
            dict: 통계 정보 (전체, 완료, 미완료 개수)
        """
        total = len(self.todos)
        completed = len(self.get_completed_todos())
        incomplete = len(self.get_incomplete_todos())
        
        return {
            "total": total,
            "completed": completed,
            "incomplete": incomplete
        }
    
    def update_next_id(self):
        """다음 ID 값을 현재 최대 ID + 1로 업데이트"""
        if self.todos:
            max_id = max(todo.id for todo in self.todos)
            self._next_id = max_id + 1
        else:
            self._next_id = 1
 
 
# ============== FileHandler 클래스 (파일 관리) ==============
 
class FileHandler:
    """
    파일 입출력을 담당하는 클래스
    
    역할:
    - JSON 파일 읽기/쓰기 전담
    - 파일 관련 예외 처리
    - 데이터 변환 (Todo 객체 <-> JSON)
    
    SRP (Single Responsibility Principle): 파일 처리만 담당
    """
    
    def __init__(self, filename: str = "todos.json"):
        """
        FileHandler 초기화
        
        Args:
            filename (str): 저장/불러올 파일 이름
        """
        self.filename = filename
    
    def load(self, manager: TodoManager) -> bool:
        """
        JSON 파일에서 할 일 목록을 불러와 TodoManager에 로드
        
        Args:
            manager (TodoManager): 할 일을 로드할 매니저 객체
        
        Returns:
            bool: 로드 성공 여부
        """
        try:
            if not os.path.exists(self.filename):
                print("✓ 새로운 할 일 목록을 시작합니다.")
                return True
            
            with open(self.filename, 'r', encoding='utf-8') as file:
                data = json.load(file)
                
                # 딕셔너리 리스트를 Todo 객체 리스트로 변환
                for item in data:
                    todo = Todo.from_dict(item)
                    manager.todos.append(todo)
                
                # 다음 ID 업데이트
                manager.update_next_id()
                
                print(f"✓ {len(data)}개의 할 일을 불러왔습니다.")
                return True
        
        except json.JSONDecodeError:
            print("⚠ 파일 형식이 올바르지 않습니다. 새로 시작합니다.")
            return False
        
        except Exception as e:
            print(f"⚠ 파일 로드 오류: {e}")
            return False
    
    def save(self, manager: TodoManager) -> bool:
        """
        TodoManager의 할 일 목록을 JSON 파일로 저장
        
        Args:
            manager (TodoManager): 저장할 할 일이 담긴 매니저 객체
        
        Returns:
            bool: 저장 성공 여부
        """
        try:
            # Todo 객체 리스트를 딕셔너리 리스트로 변환
            data = [todo.to_dict() for todo in manager.get_all_todos()]
            
            with open(self.filename, 'w', encoding='utf-8') as file:
                json.dump(data, file, ensure_ascii=False, indent=2)
            
            print("✓ 저장되었습니다.")
            return True
        
        except Exception as e:
            print(f"⚠ 저장 실패: {e}")
            return False
 
 
# ============== TodoUI 클래스 (사용자 인터페이스) ==============
 
class TodoUI:
    """
    사용자 인터페이스를 담당하는 클래스
    
    역할:
    - 메뉴 출력 및 사용자 입력 처리
    - 화면 표시 및 메시지 출력
    - 사용자와의 상호작용 전담
    
    SRP: UI/UX만 담당, 비즈니스 로직과 분리
    """
    
    @staticmethod
    def show_menu():
        """메인 메뉴 출력"""
        print("\n" + "="*50)
        print("📌 할 일 관리 프로그램 (OOP 버전)")
        print("="*50)
        print("1. 할 일 추가")
        print("2. 할 일 목록 보기")
        print("3. 할 일 완료 표시")
        print("4. 할 일 삭제")
        print("5. 저장하고 종료")
        print("6. 저장하지 않고 종료")
        print("="*50)
    
    @staticmethod
    def get_menu_choice() -> str:
        """
        사용자 메뉴 선택 입력받기
        
        Returns:
            str: 선택한 메뉴 번호
        """
        return input("메뉴를 선택하세요 (1-6): ").strip()
    
    @staticmethod
    def get_task_input() -> str:
        """
        할 일 내용 입력받기
        
        Returns:
            str: 입력받은 할 일 내용
        """
        print("\n" + "="*50)
        print("📝 할 일 추가")
        print("="*50)
        return input("할 일을 입력하세요: ").strip()
    
    @staticmethod
    def get_todo_id_input(prompt: str) -> Optional[int]:
        """
        할 일 ID 입력받기
        
        Args:
            prompt (str): 입력 안내 메시지
        
        Returns:
            int: 입력받은 ID (실패 시 None)
        """
        try:
            return int(input(f"\n{prompt}: "))
        except ValueError:
            print("⚠ 올바른 숫자를 입력해주세요.")
            return None
    
    @staticmethod
    def get_confirmation(message: str) -> bool:
        """
        사용자 확인 입력받기
        
        Args:
            message (str): 확인 메시지
        
        Returns:
            bool: 확인 여부 (y면 True)
        """
        response = input(f"{message} (y/n): ").lower().strip()
        return response == 'y'
    
    @staticmethod
    def display_todos(todos: List[Todo], title: str = "할 일 목록"):
        """
        할 일 목록 출력
        
        Args:
            todos (list): 출력할 Todo 객체 리스트
            title (str): 제목
        """
        print("\n" + "="*50)
        print(f"📋 {title}")
        print("="*50)
        
        if not todos:
            print("등록된 할 일이 없습니다.")
            return
        
        for todo in todos:
            print(todo)
    
    @staticmethod
    def display_statistics(stats: Dict[str, int]):
        """
        통계 정보 출력
        
        Args:
            stats (dict): 통계 정보
        """
        print(f"\n총 {stats['total']}개 (완료: {stats['completed']}개, "
              f"미완료: {stats['incomplete']}개)")
    
    @staticmethod
    def show_message(message: str):
        """
        일반 메시지 출력
        
        Args:
            message (str): 출력할 메시지
        """
        print(message)
    
    @staticmethod
    def wait_for_enter():
        """사용자가 Enter를 누를 때까지 대기"""
        input("\n계속하려면 Enter를 누르세요...")
 
 
# ============== TodoApp 클래스 (애플리케이션 컨트롤러) ==============
 
class TodoApp:
    """
    애플리케이션의 전체 흐름을 제어하는 클래스
    
    역할:
    - 다른 클래스들을 조합하여 전체 프로그램 실행
    - 메뉴별 기능 호출 및 조율
    - 프로그램의 메인 루프 관리
    
    이 클래스는 Controller 역할 (MVC 패턴의 C)
    """
    
    def __init__(self, filename: str = "todos.json"):
        """
        TodoApp 초기화
        
        Args:
            filename (str): 데이터 파일 이름
        """
        self.manager = TodoManager()
        self.file_handler = FileHandler(filename)
        self.ui = TodoUI()
    
    def run(self):
        """애플리케이션 메인 실행"""
        print("\n" + "🎯 할 일 관리 프로그램을 시작합니다! (OOP 버전)")
        print("="*50)
        
        # 파일에서 데이터 로드
        self.file_handler.load(self.manager)
        
        # 메인 루프
        while True:
            self.ui.show_menu()
            choice = self.ui.get_menu_choice()
            
            if choice == '1':
                self._handle_add_todo()
            elif choice == '2':
                self._handle_view_todos()
            elif choice == '3':
                self._handle_complete_todo()
            elif choice == '4':
                self._handle_delete_todo()
            elif choice == '5':
                self._handle_save_and_exit()
                break
            elif choice == '6':
                self._handle_exit_without_save()
                break
            else:
                self.ui.show_message("⚠ 1-6 사이의 숫자를 입력해주세요.")
            
            self.ui.wait_for_enter()
    
    def _handle_add_todo(self):
        """할 일 추가 처리"""
        task = self.ui.get_task_input()
        
        todo = self.manager.add_todo(task)
        if todo:
            self.ui.show_message(f"✓ '{task}'가 추가되었습니다.")
        else:
            self.ui.show_message("⚠ 할 일을 입력해주세요.")
    
    def _handle_view_todos(self):
        """할 일 목록 보기 처리"""
        todos = self.manager.get_all_todos()
        self.ui.display_todos(todos)
        
        stats = self.manager.get_statistics()
        self.ui.display_statistics(stats)
    
    def _handle_complete_todo(self):
        """할 일 완료 처리"""
        print("\n" + "="*50)
        print("✅ 완료 표시")
        print("="*50)
        
        incomplete = self.manager.get_incomplete_todos()
        
        if not incomplete:
            self.ui.show_message("완료할 할 일이 없습니다. 모두 완료했습니다! 🎉")
            return
        
        self.ui.show_message("미완료 항목:")
        for todo in incomplete:
            print(f"  {todo}")
        
        todo_id = self.ui.get_todo_id_input("완료 처리할 번호를 입력하세요")
        
        if todo_id is None:
            return
        
        todo = self.manager.find_todo_by_id(todo_id)
        if not todo:
            self.ui.show_message("⚠ 해당 번호의 할 일이 없습니다.")
            return
        
        if self.manager.complete_todo(todo_id):
            self.ui.show_message(f"✓ '{todo.task}'를 완료 처리했습니다!")
        else:
            self.ui.show_message("⚠ 이미 완료된 항목입니다.")
    
    def _handle_delete_todo(self):
        """할 일 삭제 처리"""
        print("\n" + "="*50)
        print("🗑️  할 일 삭제")
        print("="*50)
        
        todos = self.manager.get_all_todos()
        if not todos:
            self.ui.show_message("삭제할 할 일이 없습니다.")
            return
        
        self.ui.display_todos(todos)
        
        todo_id = self.ui.get_todo_id_input("삭제할 번호를 입력하세요")
        
        if todo_id is None:
            return
        
        todo = self.manager.find_todo_by_id(todo_id)
        if not todo:
            self.ui.show_message("⚠ 해당 번호의 할 일이 없습니다.")
            return
        
        if self.ui.get_confirmation(f"'{todo.task}'를 삭제하시겠습니까?"):
            deleted = self.manager.delete_todo(todo_id)
            if deleted:
                self.ui.show_message(f"✓ '{deleted.task}'가 삭제되었습니다.")
        else:
            self.ui.show_message("✓ 삭제가 취소되었습니다.")
    
    def _handle_save_and_exit(self):
        """저장하고 종료"""
        self.file_handler.save(self.manager)
        self.ui.show_message("\n👋 프로그램을 종료합니다. 수고하셨습니다!")
    
    def _handle_exit_without_save(self):
        """저장하지 않고 종료"""
        if self.ui.get_confirmation("⚠ 저장하지 않고 종료하시겠습니까?"):
            self.ui.show_message("\n👋 프로그램을 종료합니다.")
        else:
            self.ui.show_message("✓ 계속 진행합니다.")
            self.run()  # 메인 루프로 돌아감
 
 
# ============== 프로그램 시작 ==============
 
def main():
    """메인 함수"""
    app = TodoApp()
    app.run()
 
 
if __name__ == "__main__":
    try:
        main()
    except KeyboardInterrupt:
        print("\n\n⚠ 프로그램이 중단되었습니다.")
    except Exception as e:
        print(f"\n⚠ 예상치 못한 오류가 발생했습니다: {e}")
```


## 📊 성능 비교

| 측면 | 절차지향 | 객체지향 |
|--|--|--|
| 초기 개발 속도 | 빠름 | 느림 (설계 필요) |
| 유지보수 속도 | 느림 (코드 찾기 어려움) | 빠름 (책임 명확) |
| 확장 난이도 | 높음 (기존 코드 수정) | 낮음 (새 클래스 추가) |
| 학습 곡선 | 낮음 | 높음 |
| 코드 복잡도 | 50줄 이하 유리 | 100줄 이상 유리 |

</details>

---

<details>
<summary>📘 실습 4: ChatGPT vs Claude 블라인드 테스트 (심사위원 : Gemini)</summary>

<br>

## 테스트 1: 논리적 분석력 
<details>
<summary>🟦 GPT 답변</summary>

<br>

<div align="center">
<img width="639" height="820" alt="image" src="https://github.com/user-attachments/assets/8642d2ea-d5ae-4e78-94a4-815e1918a20b" />
</div>

</details>

<details>
<summary>🟩 Claude 답변</summary>

<br>

<div align="center">
<img width="667" height="718" alt="image" src="https://github.com/user-attachments/assets/0735d870-7f72-4bc8-8845-9d4806fca9cc" />
</div>

</details>

<details>
<summary>📊 평가 및 분석</summary>

<br>

### 1. 체계성 (Logic & Structure)

| 대상 | 점수 | 평가 요약 |
| -- | -- | -- |
| ChatGPT | ★★★★☆ | 가독성이 매우 뛰어납니다. 화살표(→)를 활용해 '현상-결과'의 인과관계를 명확히 시각화하여 논리 흐름이 한눈에 들어옵니다. |
| Claude | ★★★★★ | 논리적 근거의 수준이 더 높습니다. 단순히 '새 일자리 창출'이라 하지 않고 'ATM 사례' 같은 구체적 반증을 들거나, '인지 노동'이라는 용어를 사용해 개념적 깊이를 더했습니다. |


### 🏆 총평 및 차이점 분석

- **GPT:**  
  정보를 **'파편화'**하여 사용자가 빠르게 습득할 수 있도록 돕는 데 최적화  

- **Claude:**  
  정보의 **'맥락'**을 설명하는 데 강점  

> **종합 승자: Claude**  
> 이유: 속도(Velocity)와 제도(Regulation)까지 고려한 더 깊은 분석

</details>

## 테스트 2: 창의적 글쓰기

<details>
<summary>🟦 GPT 답변</summary>

<br>

<div align="center">
<img width="635" height="166" alt="image" src="https://github.com/user-attachments/assets/bd4f3e58-83ba-448c-9d8d-1814c446654c" />
</div>

</details>


<details>
<summary>🟩 Claude 답변</summary>

<br>

<div align="center">
<img width="691" height="351" alt="image" src="https://github.com/user-attachments/assets/53527f23-0fda-4eff-ac2a-52b1e8332eb9" />
</div>

</details>


<details>
<summary>📊 평가 및 분석</summary>

<br>

### 1. 체계성 (Logic & Structure)

| 대상 | 점수 | 평가 요약 |
| -- | -- | -- |
| Claude | ★★★★★ | 완결성 있는 서사구조 |
| ChatGPT | ★★★☆☆ | 감성 중심 표현 |


### 🏆 총평 및 차이점 분석

- **Claude:** 구체적인 캐릭터와 상황을 설정하여 100자 안에 기승전결을 압축해 넣었다 
- **ChatGPT:** 이야기 보다는 감성 문구에 가깝다 

> **종합 승자: Claude**

</details>