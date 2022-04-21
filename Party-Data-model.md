
JSON Data

{
 "first_name": "Manish",
 "last_name":"Dhote",
 "mobileNo":"7000070840",
 "gender":"M",
 "height":"5.6",
 "weight":"60",
 "email":"manish.dhote@hotwaxsystems.com"
 "address":[
	    {
	     "TemporaryAaddress":"vijay nagar",
 	     "city":"Indore",
	     "state":"Madhya Pradesh",
	     "country":"India",
             "postalCode":"452010",
             “addressType”:”Home”
},
{
	         "permanent_address":"140 anand nagar, navlakha indore",
       	 "city":"Indore",
		 "state":"Madhya Pradesh",
         	 "postalCode":"452001",
 		 "country":"India"
 }
 ]
 }
 
 ===========================================================================================================================
 
 Data Insert Queries
 
1)  insert into party (party_id,party_type_id,status_id) values ('1000','PERSON','PARTY_ENABLED')

2)  insert into person (party_id,first_name,last_name,gender,birth_date,height,weight) values ('1000','Manish','Dhote','M','1998-11-13',5.7,60)

3)  insert into contact_mech (contact_mech_id,contact_mech_type_id,info_string) values ('1000','EMAIL_ADDRESS','manish.dhote@hotwaxsystems.com')

4)  insert into party_contact_mech (party_id,contact_mech_id,from_date) values ('1000','1000','2022-01-01 00:00:00')

5)  insert into contact_mech (contact_mech_id,contact_mech_type_id) values ('2001','TELECOM_NUMBER')

6)  insert into telecom_number (contact_mech_id,country_code,contact_number) values ('2001','91','70000840')

7)  insert into contact_mech (contact_mech_id,contact_mech_type_id) values ('3001','POSTAL_ADDRESS')

8)  insert into postal_address(contact_mech_Id,to_name,address1,city,postal_code) values ('2001','manish','sarni','indore','452001')

9)  insert into contact_mech_purpose_type(contact_mech_purpose_type) values ('PHONE_WORK')
  
10) insert into Party_contact_mech_purpose('party_id',contact_mech_id,contact_mech_purpose_type_id,fromDate*) values ('1000','1000','PHONE_WORK')

========================================================================================================================================

select Queries

Find address by the person name:-
select * from postal_address where contact_mech_id IN (select contact_mech_id from party_contact_mech where party_id IN (select party_id from person where first_name='Manish'))

======================
Find person contact number:-
select * from telecom_number where contact_mech_id IN (select contact_mech_id from party_contact_mech where party_id IN (select party_id from person where first_name='Manish'))
