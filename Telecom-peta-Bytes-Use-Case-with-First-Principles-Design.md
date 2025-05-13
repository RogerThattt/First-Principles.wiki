A large telecom operator collecting:

Call Detail Records (CDRs), logs, and packet metadata.

Customer churn signals, service usage, and network KPIs.

IoT/5G streaming data from thousands of towers and edge devices.

This results in multiple petabytes of data per month, consumed by data scientists, analysts, and real-time monitoring tools.

<html>
<body>
<!--StartFragment--><h3 data-start="631" data-end="690">🧭 <strong data-start="638" data-end="690">1. Understand Your Data Workload Characteristics</strong></h3>
<p data-start="692" data-end="762"><strong data-start="692" data-end="712">First Principle:</strong> Know your data’s shape—volume, velocity, variety.</p>
</body>
</html>

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File href="file:///C:/WINDOWS/TEMP/msohtmlclip1/01/clip.htm">
<link rel=File-List href="file:///C:/WINDOWS/TEMP/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
.font0
	{color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;}
.font5
	{color:black;
	font-size:11.0pt;
	font-weight:700;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	white-space:normal;}
.xl64
	{vertical-align:middle;
	white-space:normal;}
.xl65
	{font-weight:700;
	vertical-align:middle;
	white-space:normal;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


Aspect | Application to Telecom Use Case
-- | --
Volume | CDRs and 5G telemetry can reach petabytes/month. You must use   Delta Lake + Parquet to store efficiently.
Velocity | Real-time monitoring of dropped calls and outages via streaming   ingestion (e.g., Apache Kafka or Kinesis + Structured Streaming).
Variety | JSON logs, CSV batch CDRs, Protobuf IoT   packets. Schema evolution support (Delta Lake) is essential.
Design Implication | Use Bronze-Silver-Gold   architecture to separate raw, cleansed, and   business-ready data.



</body>

</html>





