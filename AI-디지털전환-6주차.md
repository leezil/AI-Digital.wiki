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
# 실습 3 심화: 시니어 개발자 수준의 코드 리뷰
Mission1: 객체지향(OOP) 리팩토링 요청
``` Python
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

<html>
<body>
<!--StartFragment--><h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🏗️ 클래스 구조 설계</h2>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">5개의 클래스로 분리:</h3>
<div role="group" aria-label="코드" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="클립보드에 복사" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>TodoApp (컨트롤러)
</span></span><span>  ├── TodoManager (비즈니스 로직)
</span><span>  │       └── Todo (데이터 모델) 
</span><span>  ├── FileHandler (파일 입출력)
</span><span>  └── TodoUI (사용자 인터페이스)</span></code></pre></div></div>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">각 클래스의 역할:</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>1. Todo 클래스</strong> - 할 일 하나를 표현</p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">속성: id, task, completed, created_at</li>
<li class="whitespace-normal break-words pl-2">메서드: <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">mark_completed()</code>, <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">to_dict()</code>, <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">from_dict()</code></li>
<li class="whitespace-normal break-words pl-2"><strong>역할</strong>: 데이터 캡슐화, 개별 할 일 관련 동작</li>
</ul>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>2. TodoManager 클래스</strong> - 할 일 목록 관리</p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">속성: todos (Todo 객체 리스트), _next_id</li>
<li class="whitespace-normal break-words pl-2">메서드: <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">add_todo()</code>, <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">delete_todo()</code>, <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">complete_todo()</code>, <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">get_statistics()</code></li>
<li class="whitespace-normal break-words pl-2"><strong>역할</strong>: 비즈니스 로직, CRUD 작업</li>
</ul>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>3. FileHandler 클래스</strong> - 파일 처리 전담</p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">속성: filename</li>
<li class="whitespace-normal break-words pl-2">메서드: <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">load()</code>, <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">save()</code></li>
<li class="whitespace-normal break-words pl-2"><strong>역할</strong>: JSON 파일 읽기/쓰기, 데이터 변환</li>
</ul>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>4. TodoUI 클래스</strong> - 사용자 인터페이스 전담</p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">메서드: <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">show_menu()</code>, <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">get_input()</code>, <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">display_todos()</code></li>
<li class="whitespace-normal break-words pl-2"><strong>역할</strong>: 화면 출력, 사용자 입력 처리</li>
</ul>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>5. TodoApp 클래스</strong> - 전체 조율</p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">속성: manager, file_handler, ui</li>
<li class="whitespace-normal break-words pl-2">메서드: <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">run()</code>, <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">_handle_add_todo()</code> 등</li>
<li class="whitespace-normal break-words pl-2"><strong>역할</strong>: 애플리케이션 흐름 제어</li>
</ul>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🎯 메서드 역할</h2>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">핵심 메서드 설명:</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Todo.mark_completed()</strong></p>
<div role="group" aria-label="python 코드" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="클립보드에 복사" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">python</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code class="language-python" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(110, 118, 135);"># 할 일을 완료 상태로 변경</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># 반환: 성공 여부 (이미 완료면 False)</span><span>
</span></span><span><span>todo</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>mark_completed</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>  </span><span class="token token" style="color: rgb(110, 118, 135);"># 자신의 상태를 직접 변경</span></span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>TodoManager.add_todo()</strong></p>
<div role="group" aria-label="python 코드" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="클립보드에 복사" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">python</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code class="language-python" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(110, 118, 135);"># 새 Todo 객체 생성하고 리스트에 추가</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># 입력 검증 포함</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># 반환: 생성된 Todo 객체 (실패 시 None)</span></span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>FileHandler.save()</strong></p>
<div role="group" aria-label="python 코드" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="클립보드에 복사" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">python</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code class="language-python" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(110, 118, 135);"># TodoManager의 모든 Todo를 JSON으로 저장</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># Todo 객체 → 딕셔너리 → JSON 변환</span></span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>TodoUI.display_todos()</strong></p>
<div role="group" aria-label="python 코드" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="클립보드에 복사" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">python</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code class="language-python" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(110, 118, 135);"># Todo 객체 리스트를 보기 좋게 출력</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># UI만 담당, 로직은 포함하지 않음</span></span></code></pre></div></div>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🌟 왜 OOP가 더 좋은가?</h2>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">✅ 1. 책임 분리 (Single Responsibility)</h3>
<div role="group" aria-label="python 코드" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="클립보드에 복사" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">python</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code class="language-python" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(110, 118, 135);"># 절차지향: 한 함수가 여러 일을 함</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">def</span><span> </span><span class="token token" style="color: rgb(0, 81, 194);">add_todo</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span>todos</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(129, 0, 194);">print</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(0, 128, 0);">"메뉴"</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>        </span><span class="token token" style="color: rgb(110, 118, 135);"># UI</span><span>
</span></span><span><span>    task </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> </span><span class="token token" style="color: rgb(179, 74, 0);">input</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>       </span><span class="token token" style="color: rgb(110, 118, 135);"># 입력</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(129, 0, 194);">if</span><span> </span><span class="token token" style="color: rgb(129, 0, 194);">not</span><span> task</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span> </span><span class="token token" style="color: rgb(129, 0, 194);">return</span><span>  </span><span class="token token" style="color: rgb(110, 118, 135);"># 검증</span><span>
</span></span><span><span>    todos</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>append</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>    </span><span class="token token" style="color: rgb(110, 118, 135);"># 로직</span><span>
</span></span><span><span>    save_file</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>          </span><span class="token token" style="color: rgb(110, 118, 135);"># 파일</span><span>
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># 객체지향: 각자의 책임만</span><span>
</span></span><span><span>ui</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>get_input</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>      </span><span class="token token" style="color: rgb(110, 118, 135);"># UI만</span><span>
</span></span><span><span>manager</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>add_todo</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>  </span><span class="token token" style="color: rgb(110, 118, 135);"># 로직만</span><span>
</span></span><span><span>file_handler</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>save</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span> </span><span class="token token" style="color: rgb(110, 118, 135);"># 파일만</span></span></code></pre></div></div>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">✅ 2. 유지보수 용이</h3>
<div role="group" aria-label="python 코드" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="클립보드에 복사" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">python</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code class="language-python" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(110, 118, 135);"># 파일 저장 방식 변경 시</span><span>
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># 절차지향: 여러 함수 수정</span><span>
</span></span><span><span>save_todos</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span> 수정
</span></span><span><span>load_todos</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span> 수정
</span></span><span><span>main</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span> 여러 곳 수정
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># 객체지향: FileHandler만 교체</span><span>
</span></span><span><span>app</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>file_handler </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> DatabaseHandler</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>  </span><span class="token token" style="color: rgb(110, 118, 135);"># 한 줄!</span></span></code></pre></div></div>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">✅ 3. 재사용성</h3>
<div role="group" aria-label="python 코드" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="클립보드에 복사" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">python</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code class="language-python" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(110, 118, 135);"># 다른 프로젝트에서 재사용</span><span>
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># 절차지향: 함수 복사</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># 객체지향: import만</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">from</span><span> todo_manager </span><span class="token token" style="color: rgb(129, 0, 194);">import</span><span> TodoManager
</span></span><span><span>manager </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> TodoManager</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>  </span><span class="token token" style="color: rgb(110, 118, 135);"># 바로 사용</span></span></code></pre></div></div>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">✅ 4. 확장성</h3>
<div role="group" aria-label="python 코드" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="클립보드에 복사" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">python</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code class="language-python" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(110, 118, 135);"># 새 기능 추가</span><span>
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># 기존 코드는 그대로, 새 클래스 추가</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">class</span><span> </span><span class="token token" style="color: rgb(179, 74, 0);">RecurringTodo</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span>Todo</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(129, 0, 194);">def</span><span> </span><span class="token token" style="color: rgb(0, 81, 194);">__init__</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span>self</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span> task</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span> todo_id</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span> interval</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>
</span></span><span><span>        </span><span class="token token" style="color: rgb(179, 74, 0);">super</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>__init__</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span>task</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span> todo_id</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span>        self</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>interval </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> interval
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># TodoManager는 수정 없이도 사용 가능</span></span></code></pre></div></div>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">✅ 5. 테스트 용이성</h3>
<div role="group" aria-label="python 코드" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="클립보드에 복사" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">python</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code class="language-python" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(110, 118, 135);"># UI 없이 로직만 테스트 가능</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">def</span><span> </span><span class="token token" style="color: rgb(0, 81, 194);">test_add_todo</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>
</span></span><span><span>    manager </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> TodoManager</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span>    todo </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> manager</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>add_todo</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(0, 128, 0);">"테스트"</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(129, 0, 194);">assert</span><span> </span><span class="token token" style="color: rgb(179, 74, 0);">len</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span>manager</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>get_all_todos</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span> </span><span class="token token" style="color: rgb(20, 24, 31);">==</span><span> </span><span class="token token" style="color: rgb(0, 128, 128);">1</span></span></code></pre></div></div>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">✅ 6. 협업 편의성</h3>
<div role="group" aria-label="python 코드" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="클립보드에 복사" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">python</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code class="language-python" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(110, 118, 135);"># 개발자 A: TodoUI 담당</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># 개발자 B: TodoManager 담당</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># 개발자 C: FileHandler 담당</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># → 충돌 없이 독립적으로 작업</span></span></code></pre></div></div>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">📊 성능 비교</h2>
<div class="overflow-x-auto w-full px-2 mb-6">
측면 | 절차지향 | 객체지향
-- | -- | --
초기 개발 속도 | 빠름 | 느림 (설계 필요)
유지보수 속도 | 느림 (코드 찾기 어려움) | 빠름 (책임 명확)
확장 난이도 | 높음 (기존 코드 수정) | 낮음 (새 클래스 추가)
학습 곡선 | 낮음 | 높음
코드 복잡도 | 50줄 이하 유리 | 100줄 이상 유리

</div><!--EndFragment-->
</body>
</html>

# 실습 4: ChatGPT vs Calude 블라인드 테스트 (심사위원 : Gemini)

테스트 1: 논리적 분석력 ( A: GPT, B: Claude )

<html>
<body>
<!--StartFragment--><html><head></head><body><h3 data-path-to-node="3" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">1. 체계성 (Logic &amp; Structure)</h3>
| 대상 | 점수 | 평가 요약|
| -- | -- | -- |
| 답변 A | ★★★★☆ | 가독성이 매우 뛰어납니다. 화살표(→)를 활용해 '현상-결과'의 인과관계를 명확히 시각화하여 논리 흐름이 한눈에 들어옵니다.|
| 답변 B | ★★★★★ | 논리적 근거의 수준이 더 높습니다. 단순히 '새 일자리 창출'이라 하지 않고 'ATM 사례' 같은 구체적 반증을 들거나, '인지 노동'이라는 용어를 사용해 개념적 깊이를 더했습니다.|

<hr data-path-to-node="9" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><h3 data-path-to-node="10" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">🏆 총평 및 차이점 분석</h3><ul data-path-to-node="11" style="padding-inline-start: 32px; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p data-path-to-node="11,0,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="11,0,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">답변 A (GPT 추정 스타일):</b> * 정보를 **'파편화'**하여 사용자가 빠르게 습득할 수 있도록 돕는 데 최적화되어 있습니다. "결론부터 말하자면 이렇다"는 느낌의 속도감 있는 정리가 특징입니다.</p></li><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p data-path-to-node="11,1,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="11,1,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">답변 B (Claude 추정 스타일):</b> * 정보의 **'맥락'**을 설명하는 데 강점이 있습니다. "과거 산업혁명은 이랬으나 지금은 속도가 다르다"는 식의 비교 분석을 통해 입체적인 관점을 제공합니다.</p></li></ul><blockquote data-path-to-node="12" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p data-path-to-node="12,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="12,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">종합 승자: 답변 B</b></p><p data-path-to-node="12,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">이유: 두 답변 모두 훌륭하지만, B가 단순히 찬반을 나누는 것을 넘어 **속도(Velocity)**와 **제도(Regulation)**라는 변수를 추가해 더 심도 있는 논리 체계를 구축했기 때문입니다.</p></blockquote></body></html><!--EndFragment-->
</body>
</html>

테스트 2: 창의적 글쓰기 ( A: Claude, B: GPT )

<html>
<body>
<!--StartFragment--><html><head></head><body><h3 data-path-to-node="2" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">1. 체계성 (Logic &amp; Structure)</h3>
대상 | 점수 | 평가 요약
-- | -- | --
답변 A | ★★★★★ | 완결성 있는 서사구조를 갖췄습니다. [배경 설정 → 갈등 발생(사진) → 신체적 반응(떨림) → 행동(사직서) → 주제 의식]으로 이어지는 흐름이 매우 탄탄합니다.
답변 B | ★★★☆☆ | 이미지 중심의 나열입니다. 기승전결보다는 '외로움', '울음'이라는 키워드를 던져 독자가 상상하게 만드는 방식입니다. 논리적 연결보다는 분위기 전달에 치중했습니다.

<hr data-path-to-node="8" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><h3 data-path-to-node="9" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">🏆 총평 및 차이점 분석</h3><ul data-path-to-node="10" style="padding-inline-start: 32px; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p data-path-to-node="10,0,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="10,0,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">답변 A:</b> 질문의 의도인 '짧은 이야기'에 더 충실합니다. 구체적인 캐릭터와 상황을 설정하여 100자라는 제한된 분량 안에 <b data-path-to-node="10,0,0" data-index-in-node="69" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">기승전결을 완벽히 압축</b>해 넣었습니다. AI가 감정을 가지게 되었을 때 발생할 수 있는 윤리적 딜레마를 '사직서'라는 상징적 매개체로 잘 풀어냈습니다.</p></li><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p data-path-to-node="10,1,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="10,1,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">답변 B:</b> 이야기라기보다는 **'감성 문구'**에 가깝습니다. 인과관계보다는 정서적 공감대를 건드리는 데 집중했으나, 서사적 재미를 기대한 독자에게는 다소 막연하게 느껴질 수 있습니다.</p></li></ul><blockquote data-path-to-node="11" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p data-path-to-node="11,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="11,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">종합 승자: 답변 A</b></p><p data-path-to-node="11,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">이유: 짧은 글쓰기일수록 구체적인 '장면'을 보여주는 것이 중요한데, A는 <b data-path-to-node="11,0" data-index-in-node="54" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">캐릭터의 고뇌와 행동의 변화</b>를 명확히 보여주어 독자의 몰입감을 훨씬 더 끌어올렸습니다.</p></blockquote></body></html><!--EndFragment-->
</body>
</html>



