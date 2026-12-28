FROM python:3.12.0a1-alpine 
WORKDIR /app
COPY *.py /app/ 
COPY *.ini /app/ 
COPY *.txt /app/ 
RUN pip3 install -r requirements.txt
CMD ["uwsgi","--ini" "payment.ini"]