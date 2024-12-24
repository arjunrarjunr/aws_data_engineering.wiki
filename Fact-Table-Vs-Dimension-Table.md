<html>
<body>
<!--StartFragment--><html><head></head><body><p>In data warehousing, <strong>fact tables</strong> and <strong>dimension tables</strong> are two core components of a star schema or snowflake schema used for organizing data.</p>
<h3><strong>Fact Table</strong></h3>
<ul>
<li><strong>Definition</strong>: A fact table contains the quantitative data (measurable information) related to business processes. It stores the metrics or facts of a business event and is often used for analysis.</li>
<li><strong>Characteristics</strong>:
<ol>
<li>Contains <strong>numerical values</strong> (e.g., sales amount, quantity sold).</li>
<li>Includes <strong>foreign keys</strong> to connect to dimension tables.</li>
<li>Represents <strong>transactions or measurements</strong>.</li>
<li>Typically <strong>large</strong> in size due to high granularity (detailed records).</li>
</ol>
</li>
<li><strong>Example</strong>:

Date Key | Product Key | Customer Key | Sales Amount | Quantity Sold
-- | -- | -- | -- | --
20231201 | 101 | 1001 | 500 | 2


<h3><strong>Relationship</strong>:</h3>
<ul>
<li>Fact tables connect to dimension tables using foreign key-primary key relationships.</li>
<li>Example: In a sales analysis, the fact table contains "sales amount," and the dimension tables provide details like "product name" or "customer city."</li>
</ul></body></html><!--EndFragment-->
</body>
</html>