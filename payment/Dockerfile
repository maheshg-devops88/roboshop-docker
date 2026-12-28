FROM python:3.9
WORKDIR /app
COPY *.py /app/ 
COPY *.ini /app/ 
COPY *.txt /app/ 
RUN pip3 install -r requirements.txt
CMD ["uwsgi","--ini" "payment.ini"]