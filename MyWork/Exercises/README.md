# Вправи з SQL

Бонусні задачі з репозиторію курсу. За кожну дають 1 бал, всього їх 15 —
три теми: joins, group_by і subqueries.

Рішення лежать у папці [solutions](solutions). Умова кожної задачі — в коментарях
нагорі того самого файла, тому окремо їх сюди не копіюю.

Здавав одним PR до залікового тижня, щоб бали йшли по повній ставці.
Автотести пройшли на всіх трьох наборах даних (base, 10k, 100k):
[Вправи - Степаненко ІМ-051](https://github.com/ZheniaTrochun/db-intro-course/pull/560)

Найбільше возні було з min_semester_for_course — там пререквізити курсів
ідуть ланцюжком, тож довелося рахувати семестр рекурсивним CTE. І ще в
university_activities спочатку загубив дублікати через звичайний UNION,
помітив тільки коли звіряв кількість рядків.

| # | Задача | Розв'язок |
|---|--------|-----------|
| 1 | [joins/students_at_risk](https://github.com/ZheniaTrochun/db-intro-course/blob/master/exercises/joins/students_at_risk.sql) | [students_at_risk.sql](solutions/joins/students_at_risk.sql) |
| 2 | [joins/course_teachers](https://github.com/ZheniaTrochun/db-intro-course/blob/master/exercises/joins/course_teachers.sql) | [course_teachers.sql](solutions/joins/course_teachers.sql) |
| 3 | [joins/professor_not_curator](https://github.com/ZheniaTrochun/db-intro-course/blob/master/exercises/joins/professor_not_curator.sql) | [professor_not_curator.sql](solutions/joins/professor_not_curator.sql) |
| 4 | [joins/course_prerequisites](https://github.com/ZheniaTrochun/db-intro-course/blob/master/exercises/joins/course_prerequisites.sql) | [course_prerequisites.sql](solutions/joins/course_prerequisites.sql) |
| 5 | [joins/university_activities](https://github.com/ZheniaTrochun/db-intro-course/blob/master/exercises/joins/university_activities.sql) | [university_activities.sql](solutions/joins/university_activities.sql) |
| 6 | [group_by/enrolment_stats](https://github.com/ZheniaTrochun/db-intro-course/blob/master/exercises/group_by/enrolment_stats.sql) | [enrolment_stats.sql](solutions/group_by/enrolment_stats.sql) |
| 7 | [group_by/popular_courses](https://github.com/ZheniaTrochun/db-intro-course/blob/master/exercises/group_by/popular_courses.sql) | [popular_courses.sql](solutions/group_by/popular_courses.sql) |
| 8 | [group_by/student_average_grade](https://github.com/ZheniaTrochun/db-intro-course/blob/master/exercises/group_by/student_average_grade.sql) | [student_average_grade.sql](solutions/group_by/student_average_grade.sql) |
| 9 | [group_by/student_success_rate](https://github.com/ZheniaTrochun/db-intro-course/blob/master/exercises/group_by/student_success_rate.sql) | [student_success_rate.sql](solutions/group_by/student_success_rate.sql) |
| 10 | [group_by/successful_groups](https://github.com/ZheniaTrochun/db-intro-course/blob/master/exercises/group_by/successful_groups.sql) | [successful_groups.sql](solutions/group_by/successful_groups.sql) |
| 11 | [subqueries/above_average_students_per_group](https://github.com/ZheniaTrochun/db-intro-course/blob/master/exercises/subqueries/above_average_students_per_group.sql) | [above_average_students_per_group.sql](solutions/subqueries/above_average_students_per_group.sql) |
| 12 | [subqueries/busiest_teachers](https://github.com/ZheniaTrochun/db-intro-course/blob/master/exercises/subqueries/busiest_teachers.sql) | [busiest_teachers.sql](solutions/subqueries/busiest_teachers.sql) |
| 13 | [subqueries/min_semester_for_course](https://github.com/ZheniaTrochun/db-intro-course/blob/master/exercises/subqueries/min_semester_for_course.sql) | [min_semester_for_course.sql](solutions/subqueries/min_semester_for_course.sql) |
| 14 | [subqueries/students_with_many_enrolments](https://github.com/ZheniaTrochun/db-intro-course/blob/master/exercises/subqueries/students_with_many_enrolments.sql) | [students_with_many_enrolments.sql](solutions/subqueries/students_with_many_enrolments.sql) |
| 15 | [subqueries/top_5_students](https://github.com/ZheniaTrochun/db-intro-course/blob/master/exercises/subqueries/top_5_students.sql) | [top_5_students.sql](solutions/subqueries/top_5_students.sql) |
