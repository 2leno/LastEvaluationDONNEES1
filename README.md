# LastEvaluationDONNEES1

## Code SQL :

```bash
# 1°/
select id, first_name, last_name from employee where team_id is null;
```

---

```bash
# 2°/
select e.id, e.first_name, e.last_name from employee e left join leave l on e.id = l.employee_id where l.id is null;
```

---

```bash
# 3°/
select l.id as leave_id, l.start_date, l.end_date, e.first_name, e.last_name, t.name as team_name from leave l join employee e on l.employee_id = e.id left join team t on e.team_id = t.id;
```

---

```bash
# 4°/
select contract_type, count(*) as nbr_employee from employee group by contract_type;
```

---

```bash
# 5°/
select count(distinct employee_id) as nbr_employee_on_leave from leave where current_date between start_date and end_date;
```

---

```bash
# 6°/
select e.id, e.first_name, e.last_name, t.name as team_name from employee e join leave l on e.id = l.employee_id left join team t on e.team_id = t.id where current_date between l.start_date and l.end_date;
```

---

## Objectif :

- **1** _->_ employés qui n’ont pas d’équipe.
- **2** _->_ employés qui n’ont jamais pris de congé de leur vie.
- **3** _->_ liste des congés (employés + groupe).
- **4** _->_ nombre d'employés par type de contrat.
- **5** _->_ nombre d'employés en congé aujourd'hui.
- **6** _->_ détails des employés en congé aujourd'hui.

---

## Info :

|               |                            |
| ------------- | -------------------------- |
| `Author`      | [Lucas Andrianina]()       |
| `Ref Student` | [STD24028]()               |
| `Mail`        | [hei.lucas.13@gmail.com]() |
