`<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<jaxb:bindings xmlns:jaxb="https://jakarta.ee/xml/ns/jaxb" xmlns:xjc="http://java.sun.com/xml/ns/jaxb/xjc"
               xmlns:xs="http://www.w3.org/2001/XMLSchema" jaxb:version="2.1">
    <jaxb:globalBindings generateElementProperty="false">
        <jaxb:javaType name="java.util.Date" xmlType="xs:dateTime"
                       parseMethod="com.chase.ccs.digital.domain.rsi.XsdDateTimeConverter.unmarshalDateTime"
                       printMethod="com.chase.ccs.digital.domain.rsi.XsdDateTimeConverter.marshalDateTime"/>
        <jaxb:javaType name="java.util.Date" xmlType="xs:date"
                       parseMethod="com.chase.ccs.digital.domain.rsi.XsdDateTimeConverter.unmarshalDate"
                       printMethod="com.chase.ccs.digital.domain.rsi.XsdDateTimeConverter.marshalDate"/>
    </jaxb:globalBindings>

    <jaxb:bindings schemaLocation="../schemas/ChannelAccountMaintenance.xsd">
        <jaxb:bindings node="//xs:element[@name='ChannelAccountMaintenanceResponse']">
            <jaxb:class name="ChannelAccountMaintenanceResponseChild"/>
        </jaxb:bindings>
    </jaxb:bindings>

    <jaxb:bindings schemaLocation="../schemas/RetrieveArrangementsForCustomer.xsd">
        <jaxb:bindings node="//xs:element[@name='RetrieveArrangementsForCustomerResponse']">
            <jaxb:class name="RetrieveArrangementsForCustomerResponseChild"/>
        </jaxb:bindings>
    </jaxb:bindings>

    <jaxb:bindings schemaLocation="../schemas/CustomerProfile.xsd">
        <jaxb:bindings node="//xs:element[@name='CustomerProfileResponse']">
            <jaxb:class name="CustomerProfileResponseChild"/>
        </jaxb:bindings>
    </jaxb:bindings>

    <!--
    <jaxb:bindings schemaLocation="../schemas/AccountServicesHeartbeat.xsd">
        <jaxb:bindings node="//xs:element[@name='AccountServicesHeartbeatResponse']">
            <jaxb:class name="AccountServicesHeartbeatResponseChild"/>
        </jaxb:bindings>
    </jaxb:bindings>
    -->
</jaxb:bindings>
`