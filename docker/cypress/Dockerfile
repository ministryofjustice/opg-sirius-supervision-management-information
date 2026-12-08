FROM cypress/included:16.4.0@sha256:f41352ed0cddbc88619935b62834d81c01be6084937d5157ddc126bac8000927

WORKDIR /root

COPY cypress/package.json .
COPY cypress/package-lock.json .
RUN npm ci --ignore-scripts

ENV CYPRESS_VIDEO=false
ENV CYPRESS_baseUrl=http://management-information:7777/management-information

COPY cypress .
