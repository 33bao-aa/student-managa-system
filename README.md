# student-managa-system

class Student:
    def __init__(self, sid, name, password="123"):
        self.id = sid
        self.name = name
        self.password = password
        self.grades = {}  

    def __str__(self):
        return f"{self.id} - {self.name}"


class Lecturer:
    def __init__(self, lid, name, password="123"):
        self.id = lid
        self.name = name
        self.password = password

    def __str__(self):
        return f"{self.id} - {self.name}"


class Course:
    def __init__(self, cid, name, credit, schedule="Mon 7:00 - 9:00"):
        self.id = cid
        self.name = name
        self.credit = credit
        self.schedule = schedule
        self.students = []           
        self.grades = {}             

    def __str__(self):
        return f"{self.id} - {self.name} ({self.credit} credits) | {self.schedule}"


# DATABASE GIẢ LẬP
class Database:
    def __init__(self):
        self.students = {}
        self.lecturers = {}
        self.courses = {}

db = Database()


# ADMIN 
class Admin:

    def create_course(self, cid, name, credit, schedule):
        if cid in db.courses:
            print(" Môn học đã tồn tại!")
            return
        db.courses[cid] = Course(cid, name, credit, schedule)
        print(" Tạo môn học thành công!")

    def modify_course(self, cid, new_name=None, new_credit=None, new_schedule=None):
        if cid not in db.courses:
            print(" Môn học không tồn tại!")
            return
        c = db.courses[cid]
        if new_name: c.name = new_name
        if new_credit: c.credit = new_credit
        if new_schedule: c.schedule = new_schedule
        print(" Cập nhật môn học thành công!")

    def delete_course(self, cid):
        if cid not in db.courses:
            print(" Môn học không tồn tại!")
            return

        # Xóa sinh viên khỏi từng course
        for sid in db.courses[cid].students:
            if cid in db.students[sid].grades:
                del db.students[sid].grades[cid]

        del db.courses[cid]
        print(" Xóa môn học thành công!")

    def view_courses(self):
        print("\n DANH SÁCH MÔN HỌC ")
        for c in db.courses.values():
            print(c)

    def create_student_account(self, sid, name, password="123"):
        if sid in db.students:
            print(" Sinh viên đã tồn tại!")
            return
        db.students[sid] = Student(sid, name, password)
        print(" Tạo tài khoản sinh viên thành công!")

    def delete_student(self, sid):
        if sid not in db.students:
            print(" Không tìm thấy sinh viên!")
            return

        # Xóa sinh viên khỏi từng course
        for c in db.courses.values():
            if sid in c.students:
                c.students.remove(sid)
            if sid in c.grades:
                del c.grades[sid]

        del db.students[sid]
        print(" Xóa sinh viên thành công!")


# LECTURER FUNCTIONS
class LecturerFunctions:

    def view_students_grades(self, cid):
        if cid not in db.courses:
            print(" Môn học không tồn tại!")
            return

        c = db.courses[cid]
        print(f"\n===== BẢNG ĐIỂM – {c.name} =====")
        for sid in c.students:
            grade = c.grades.get(sid, "Chưa có điểm")
            print(f"{sid} - {db.students[sid].name}: {grade}")

    def enter_grades(self, cid, sid, grade):
        if cid not in db.courses:
            print(" Môn học không tồn tại!")
            return
        if sid not in db.students:
            print(" Sinh viên không tồn tại!")
            return

        c = db.courses[cid]

        if sid not in c.students:
            c.students.append(sid)

        c.grades[sid] = grade
        db.students[sid].grades[cid] = grade

        print(" Nhập điểm thành công!")

    def edit_grades(self, cid, sid, new_grade):
        if cid not in db.courses:
            print(" Môn học không tồn tại!")
            return

        c = db.courses[cid]

        if sid not in c.grades:
            print(" Sinh viên chưa có điểm để sửa!")
            return

        c.grades[sid] = new_grade
        db.students[sid].grades[cid] = new_grade

        print("Cập nhật điểm thành công!")




