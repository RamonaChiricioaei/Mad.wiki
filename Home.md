Welcome to the Mad wiki!
<html lang="en-GB">
	<head>
		<meta charset="utf-8">
		<meta name="viewport" content="width=device-width">
		<style>
			article > section:first-of-type ol::before {
				display: block;
				float: center;
				width: 150px;
				margin-left: -150px;
				font-variant: small-caps;
				color: #9E9E9E;
			}
			article > section:first-of-type ol:first-of-type::before {
				content: 'Authors';
			}
			article > section:first-of-type ol {
				list-style-type: none;
				margin-left: 150px;
				counter-reset: affiliations;
			}
			article > section:first-of-type li {
				display: inline;
			}
			article > section:first-of-type li::after {
				content: ',';
			}
			article > section:first-of-type li:last-child::after {
				content: normal;
			}
			article > section:first-of-type a[property="sa:roleAffiliation"] {
				font-size: 12px;
				vertical-align: super;
			}
			article > section:first-of-type ol:not(:first-of-type) li::before {
				counter-increment: affiliations;
				content: counter(affiliations, lower-latin) '.';
				font-size: 12px;
				display: inline;
			}
			article > section:first-of-type ol:not(:first-of-type)::before {
				content: 'Affiliations';
			}
		</style>
  	</head>
 	<body prefix="schema: http://schema.org/ xsd: http://www.w3.org/2001/XMLSchema# sa: https://ns.science.ai/" bgcolor="b8c6cb">
    	<!--<header>
    		<p class="title">Universal Resource Recommender</p>
      		<p class="subtitle">UReR</p>
    	</header>-->
	    <article typeof="schema:ScholarlyArticle" resource="#">
		    <center><h1>MAd - Medical Web Advisor</h1></center>
		    <section>
				   <ol>
						<li property="schema:author" typeof="sa:ContributorRole">
							<a property="schema:author" href="https://github.com/RamonaAnca" typeof="schema:Person">
								<span property="schema:givenName">Anca-Ramona</span>
								<span property="schema:familyName">Bânțu</span>
							</a>
							<a href="#yahoo" property="sa:roleAffiliation" resource="http://mail.yahoo.com"></a>
								<sup property="sa:roleContactPoint" typeof="schema:ContactPoint">
									<a property="schema:email" href="mailto:bantu_anca@yahoo.com" title="corresponding author">&#9993;</a>
								</sup>
						</li><br>
						<li property="schema:author" typeof="sa:ContributorRole">
							<a property="schema:author" href="https://github.com/RamonaChiricioaei/Mad" typeof="schema:Person">
								<span property="schema:givenName">Ramona</span>
								<span property="schema:familyName">Chiricioaei</span>
							</a>
							<a href="#info" property="sa:roleAffiliation" resource="http://www.info.uaic.ro/bin/Main/"></a>
								<sup property="sa:roleContactPoint" typeof="schema:ContactPoint">
									<a property="schema:email" href="mailto:ramona.chiricioaei@info.uaic.ro" title="corresponding author">&#9993;</a>
								</sup>
						</li><br>
					</ol>
					<ol style="text-decoration: none;">
							<a id="university" href="http://www.uaic.ro/" typeof="schema:CollegeOrUniversity" >
								<span property="schema:name">"ALEXANDRU IOAN-CUZA" UNIVERSITY OF IAȘI</span>
							</a>
					</ol>
					<ol style="text-decoration: none;">
							<a id="infoiasi" href="http://www.info.uaic.ro/bin/Main/" typeof="schema:CollegeOrUniversity" >
								<span property="schema:name">FACULTY OF COMPUTER SCIENCE, DISTRIBUTED SYSTEMS</span>
							</a>
					</ol>
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
			1. Introduction 
			2. Architecture 
			3. Knowledge sources 
			4. Conclusion
				
