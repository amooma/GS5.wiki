# freevoipdeal.com (Dellmont / Betamax)

```
<gateway description="" identifier="gateway4" inbound="false" name="freevoipdeal" outbound="true" technology="sip">
	<gateway_settings count="6">
		<setting class_type="String" description="" name="domain" value="sip.freevoipdeal.com"/>
		<setting class_type="String" description="" name="username" value="XXXXXXXXX"/>
		<setting class_type="String" description="" name="password" value="XXXXXXXXX"/>
		<setting class_type="String" description="" name="number_source" value="sip_to_user"/>
		<setting class_type="String" description="" name="auth_source" value="sip_req_user"/>
		<setting class_type="String" description="" name="auth_pattern" value="^gateway4"/>
	</gateway_settings>
	<gateway_parameters count="1">
		<parameter class_type="Boolean" description="" name="caller-id-in-from" value="true"/>
	</gateway_parameters>
	<call_routes count="1">
		<call_route name="de-mobilfunk" position="1" routing_table="outbound">
			<route_elements count="1">
				<route_element action="match" mandatory="true" pattern="^%+49(1[5-7]%d+)$" position="1" replacement="+49%1" var_in="destination_number" var_out="destination_number"/>
				<route_element action="set" mandatory="false" pattern="^true " position="2" replacement="id" var_in="clir" var_out="hdr:Privacy"/>
				<route_element action="set" mandatory="false" pattern="^%+(%d.+)$" position="3" replacement="+%1" var_in="val:caller_id_numbers" var_out="caller_id_number"/>
			</route_elements>
		</call_route>
	</call_routes>
</gateway>
```