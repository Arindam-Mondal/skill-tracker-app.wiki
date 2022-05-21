Welcome to the skill-tracker-app wiki!


<html>
<head>
	
	<title></title>
	<meta name="generator" content="LibreOffice 6.3.6.2 (Windows)"/>
	<style type="text/css">
		@page { size: 8.5in 11in; margin: 0.79in }
		p { margin-bottom: 0.1in; direction: ltr; line-height: 115%; text-align: left; orphans: 2; widows: 2; background: transparent }
		a:link { color: #0563c1; text-decoration: underline }
	</style>
</head>
<body lang="en-IN" link="#0563c1" vlink="#800000" dir="ltr">


User 			Story 			# | User 			Story Name | User 			Story | Development
-- | -- | -- | --
US_01 | Full Stack Engineer 			Functionalities | As a Full 			Stack Engineer, I 			can 			add my profile 			  			 			While 			adding a profile, following personal information is required. 			 				 				Name 				 				Associate 				Id 				 				Mobile 				 				Email 			 			 			It also requires expertise 			level on following technical skills (Use these static list of 			skill set): 			 				 				HTML-CSS-JAVASCRIPT 				 				ANGULAR 				 				REACT 				 				SPRING 				 				RESTFUL 				 				HIBERNATE 				 				GIT 				 				DOCKER 				 				JENKINS 				 				AWS 			 			 			It also requires expertise 			level on following non-technical skills: 			 				 				SPOKEN 				 				COMMUNICATION 				 				APTITUDE 			 			 			  			 			 			Constraints: 			 				 				Expertise level for each 				skill must range between 0-20, else throw a custom exception  				 				 				Expertise level must not 				be empty or a non-numeric value, else throw a custom exception 			 			 			Validations: 			 				 				Name 				is not null, min 5 and max 30 characters. 				 				AssociateID 				is not null, min 5 and max 30 characters, and must start with 				“CTS” 				 				email 				is not null, and it should be valid email pattern, containing a 				single @. 				 				mobile 				is not null, min 10 and max 10 character and all must be numeric. 			 			 			Post Condition: 			 				 				After 				successfully adding a new profile in Database a unique userId is 				to be generated. 				 				Maintain 				date of adding the profile in database | Only API to be developed
US_02 | Full Stack Engineer 			Functionalities | As a Full 			Stack Engineer, I am 			able to 			edit my profile by providing my userid 			  			 			While 			updating the profile, I am allowed to update only expertise level 			of my skills. Update on personal information is not allowed 			  			 			 			Constraints: 			 				 				Update of profile must be 				allowed only after 10 days of adding profile or last change, else 				throw a custom exception 				 				Expertise level for each 				skill must range between 0-20  				 				 				If Invalid userid is 				provided, it must throw a custom exception 			 			 			Post Condition: 			 				 				Maintain 				date of last update in database | Only API to be developed
US_03 | Admin 			functionality | As an admin I can search 			for profile based on following criteria: 			  			 			 				 				Name: 				Initial characters of name can be provided 				 				Associate 				Id 				 				Skill: 				Skill name must be provided from above list (user-story 1), and 				only those records shall be returned which has expertise level 				greater than 10 on that skill. 			 			  			 			Considerations: 			 				 				While 				fetching the above details the API must return the personal 				information along with all skills and their respective expertise 				level.  				 				 				Skill 				details must be in descending order of expertise level. 				 				If 				any other criteria is provided for searching other than above 				mentions, application must throw a custom exception. | API and Frontend to be 			developed


</body>
</html>
















