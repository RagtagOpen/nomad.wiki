| Info  | Tag |
| ------------- | ------------- |
| Carpool leave from  | {{ carpool['leave_place'] }}  |
| Carpool arrive to  | {{ carpool['to_place'] }}  |
| Carpool leave time | {{ carpool['leave_time'] | humanize }}  |
| Carpool meet up (general)  | {{url_for('carpool.details', uuid=carpool['uuid'], _external=True)}}  |
| Driver name  | {{ carpool['driver']['name'] }}  |
| Rider name  | {{ rider['name'] }}  |