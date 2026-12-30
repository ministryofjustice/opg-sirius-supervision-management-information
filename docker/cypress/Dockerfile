FROM cypress/included:16.7.0@sha256:83cbe9429f642537260ecb496867f344103402dc6991fac4bccfe1a3abdf24bf

WORKDIR /root

COPY cypress/package.json .
COPY cypress/package-lock.json .
RUN npm ci --ignore-scripts

ENV CYPRESS_VIDEO=false
ENV CYPRESS_baseUrl=http://management-information:7777/management-information

COPY cypress .
