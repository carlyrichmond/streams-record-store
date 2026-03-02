FROM docker.elastic.co/logstash/logstash:9.3.0

COPY logstash.conf /usr/share/logstash/pipeline/logstash.conf

USER root
RUN chmod 644 /usr/share/logstash/pipeline/logstash.conf

USER logstash
