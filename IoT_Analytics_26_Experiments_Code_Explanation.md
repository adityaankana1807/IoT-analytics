# IoT Analytics and Cloud Computing — Complete Code Explanation Handbook

**26 skill experiments | Detailed walkthrough of all 78 original Python code cells**

This companion uses the exact code from the existing 26 runnable Google Colab experiments, with line numbers and explanations aligned to each original cell. All data are simulated or generated locally; the cloud-platform demonstrations model ideas without calling proprietary managed cloud services. The TLS exercise uses a real local TLS connection.

## How to use this handbook

1. Open the corresponding annotated notebook in Google Colab.
2. Read the original code and the matching line-by-line explanation. Execute cells in order or select Runtime → Run all.
3. Compare the computed output with the interpretation. Random secrets, certificate dates and measured elapsed times change each run; seeded simulations are intended to be repeatable, but environment differences can affect results.
4. Complete the extended practice task for the lab record. Explain limitations instead of treating a simulation as a deployed cloud service.

### Open-source tooling
Python standard library; NumPy; pandas; Matplotlib; SciPy where used; scikit-learn; cryptography; SQLite. Each experiment retains its own verified original reference links and tool notes. Colab is the hosted notebook execution environment, not an open-source cloud service.

## Contents

1. Simulation of a Multi-Sensor IoT Environment for Smart Monitoring
2. Design of a Virtual IoT Gateway for Heterogeneous Device Integration
3. Multi-Format IoT Telemetry Acquisition and Data Transformation
4. Simulation of Cloud-Based IoT Data Ingestion Architecture
5. Performance Evaluation of Edge-to-Cloud IoT Communication
6. Automated Data Quality Assessment and Cleansing of IoT Telemetry
7. Intelligent Missing Data Reconstruction in IoT Time-Series Streams
8. Statistical Anomaly Detection in Multivariate IoT Sensor Networks
9. Noise Suppression and Signal Enhancement in IoT Sensor Data
10. Adaptive Normalization and Standardization of IoT Telemetry
11. Temporal Feature Engineering for Intelligent IoT Analytics
12. Simulation of an AWS-Style Cloud IoT Analytics Pipeline
13. Virtual Implementation of Azure IoT Hub Device Management Architecture
14. Simulation of Google Cloud Pub/Sub-Based IoT Analytics
15. Design of a Cloud-Style Time-Series Database for IoT Monitoring
16. Development of an Interactive Cloud-Based IoT Analytics Dashboard
17. Simulation of Apache Kafka-Based Distributed IoT Event Streaming
18. Emulation of Apache Flink-Based Stateful Stream Processing
19. Real-Time Complex Event Processing for IoT Alert Generation
20. Intelligent Anomaly Detection in Continuous Industrial IoT Streams
21. Parallel IoT Stream Processing and Performance Benchmarking
22. Implementation of TLS-Based Secure IoT Telemetry Communication
23. Cryptographic Integrity Verification of IoT Data Transactions
24. Identity-Based Authentication and Role-Based Authorization of IoT Devices
25. Design of a Fault-Tolerant Multi-Service IoT Analytics Architecture
26. Development of an End-to-End Intelligent Industrial IoT Monitoring and Predictive Maintenance System

---

## Skill Experiment 01: Simulation of a Multi-Sensor IoT Environment for Smart Monitoring

**Workflow:** Virtual sensor → 120 timestamped records → descriptive statistics → four independent plots


### Code cell 1 — Original executable Python

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
rng = np.random.default_rng(42)
plt.rcParams.update({"figure.figsize":(9,3.2),"figure.dpi":95,"axes.grid":True})
n = 120
t = pd.date_range("2026-01-01", periods=n, freq="min")
df = pd.DataFrame({"timestamp": t, "device_id": "sensor-01",
                   "temperature": 28 + 3*np.sin(np.arange(n)/12) + rng.normal(0,.5,n),
                   "humidity": 60 + 5*np.cos(np.arange(n)/14) + rng.normal(0,1,n)})

df["pressure"] = 1013 + rng.normal(0,1.2,n)
df["light"] = np.maximum(0, 400 + 180*np.sin(np.arange(n)/22)+rng.normal(0,15,n))
print(df.head().round(2).to_string(index=False))
```

### Detailed explanation — Code cell 1

**Line 1.** numpy is imported as np. NumPy supplies arrays, vector operations and pseudo-random generation; np is an alias, not a different library.

**Line 2.** pandas is imported as pd. A DataFrame is a table of named columns, while a Series is one indexed column. pandas helps construct, select, summarize and export sensor data.

**Line 3.** matplotlib.pyplot is imported as plt. pyplot creates figures, axes, line charts and other diagnostic plots inside the notebook.

**Line 4.** default_rng(42) creates an independent NumPy pseudo-random generator. The seed 42 makes generated values repeatable when the code and library behavior are unchanged. It does not make them physically measured values.

**Line 5.** rcParams.update changes notebook plot defaults: figure size 9 × 3.2 inches, resolution 95 dots per inch and grid lines enabled. Explicit figsize later overrides this default.

**Line 6.** n = 120 is the number of one-minute samples. This makes a two-hour synthetic sequence covering 00:00 through 01:59, with no endpoint at 02:00.

**Line 7.** pd.date_range creates 120 evenly spaced pandas timestamps starting at 2026-01-01; freq='min' means one-minute steps. These are simulated event timestamps, not execution time.

**Line 8.** pd.DataFrame builds a table from a dictionary: keys become column names and values become columns. The timestamp array gives row count; the single string sensor-01 is broadcast to all 120 rows.

**Line 9.** np.arange(n) produces integers 0...119. The sine term introduces cyclical variation about 28 °C with amplitude 3; rng.normal(0, .5, n) adds 120 independent zero-mean Gaussian perturbations with standard deviation 0.5 °C. Array addition produces one temperature per timestamp.

**Line 10.** Humidity is a similar synthetic signal around 60%, with cosine variation of amplitude 5 and Gaussian noise of standard deviation 1 percentage point. The two signals are illustrative, not a calibrated sensor relationship.

**Line 12.** Adds pressure in hPa: 1013 is the baseline and normal(0,1.2,n) adds Gaussian variation. Assignment to a new DataFrame column expands the schema.

**Line 13.** Creates a light signal around 400 lux with sinusoidal variation and noise. np.maximum(0,array) clips negative values to zero, so negative illumination cannot be reported.

**Line 14.** head() selects the first five rows; round(2) rounds numeric display values; to_string(index=False) formats the table without the pandas row index. The unrounded df remains intact.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
cols = ["temperature","humidity","pressure","light"]
print(df[cols].describe().round(2).to_string())
assert len(df)==120 and df.timestamp.is_monotonic_increasing
```

### Detailed explanation — Code cell 2

**Line 1.** cols is a Python list storing the names of four numeric features. df[cols] selects those columns without timestamps or identifiers.

**Line 2.** describe computes count, mean, sample standard deviation, minimum, first quartile, median, third quartile and maximum. round(2) is display formatting. These are summaries over 120 readings per feature.

**Line 3.** assert is an executable check: len(df)==120 verifies the intended number of records, while is_monotonic_increasing checks that timestamps are non-decreasing. Both conditions must hold.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
fig, axes = plt.subplots(2,2,figsize=(10,6))
for ax, c, unit in zip(axes.ravel(),cols,["°C","%","hPa","lux"]):
    ax.plot(df[c]); ax.set(title=c.title(),ylabel=unit,xlabel="Sample (minute)")
plt.tight_layout(); plt.show()
```

### Detailed explanation — Code cell 3

**Line 1.** plt.subplots creates one figure containing 2 rows × 2 columns of Axes. fig represents the canvas; axes is a 2-D array of four plotting areas.

**Line 2.** axes.ravel() flattens the axes into four entries. zip pairs each axis, sensor column, and unit; for ax,c,unit unpacks each tuple.

**Line 3.** ax.plot(df[c]) uses the Series index (sample number) on x and sensor values on y. ax.set gives the title and physical unit; separate plots avoid mixing °C, %, hPa and lux on a common scale.

**Line 4.** tight_layout adjusts spacing to avoid clipped labels and show displays the final figure.

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

120 rows are generated. The first temperature is about 28.15 °C; the stored sample mean is 28.53 °C, humidity 60.44%, pressure 1013.08 hPa and light 411.07 lux. For the line chart, peaks and troughs represent the injected periodic trend; jaggedness is synthetic noise. The assertion checks count and order, not calibration.

## Extended practice

Change n to 240 and frequency to 30s; explain why the duration stays about two hours. Alter the amplitude 3 to 6 and compare temperature variability.

## Engineering limitations and deployment considerations

Random data are simulated; Gaussian readings are not constrained except for light. Timestamps are naïve (no timezone), so a production system should use a defined time standard and validate sensor bounds.


### Original experiment references

- NumPy — https://numpy.org/doc/stable/
- pandas — https://pandas.pydata.org/docs/
- Matplotlib — https://matplotlib.org/stable/
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)


---

## Skill Experiment 02: Design of a Virtual IoT Gateway for Heterogeneous Device Integration

**Workflow:** Three heterogeneous dictionaries → field mapping + unit conversion → canonical gateway records → validation + JSON


### Code cell 1 — Original executable Python

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
rng = np.random.default_rng(42)
plt.rcParams.update({"figure.figsize":(9,3.2),"figure.dpi":95,"axes.grid":True})

devices = [{"node":"T1","temp_c":29.2},{"id":"H1","rh":67},{"device":"P1","mv":3300}]
print(devices)
```

### Detailed explanation — Code cell 1

**Line 1.** numpy is imported as np. NumPy supplies arrays, vector operations and pseudo-random generation; np is an alias, not a different library.

**Line 2.** pandas is imported as pd. A DataFrame is a table of named columns, while a Series is one indexed column. pandas helps construct, select, summarize and export sensor data.

**Line 3.** matplotlib.pyplot is imported as plt. pyplot creates figures, axes, line charts and other diagnostic plots inside the notebook.

**Line 4.** default_rng(42) creates an independent NumPy pseudo-random generator. The seed 42 makes generated values repeatable when the code and library behavior are unchanged. It does not make them physically measured values.

**Line 5.** rcParams.update changes notebook plot defaults: figure size 9 × 3.2 inches, resolution 95 dots per inch and grid lines enabled. Explicit figsize later overrides this default.

**Line 7.** devices is a list of three Python dictionaries, each mimicking a different device's message schema. T1 uses node/temp_c; H1 uses id/rh; P1 uses device/mv. The keys differ even though the gateway needs one common record structure.

**Line 8.** print displays the raw list exactly as received; no parsing or conversion has yet occurred.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
records=[]
for d in devices:
    if "temp_c" in d: rec=(d["node"],"temperature",d["temp_c"],"C")
    elif "rh" in d: rec=(d["id"],"humidity",d["rh"],"%")
    else: rec=(d["device"],"voltage",d["mv"]/1000,"V")
    records.append(dict(zip(["device_id","metric","value","unit"],rec)))
gateway=pd.DataFrame(records)
gateway["timestamp"]=pd.Timestamp("2026-01-01T00:00:00")
print(gateway.to_string(index=False))
```

### Detailed explanation — Code cell 2

**Lines 1–2.** records starts as an empty list. The for loop visits each device dictionary as d, so the subsequent branch runs once per message.

**Line 3.** if 'temp_c' in d tests whether a key is present. For T1, rec becomes a four-element tuple: device ID T1, metric temperature, value 29.2, unit C.

**Line 4.** elif makes the next test mutually exclusive with the first. H1 maps id → canonical device_id, rh → value, metric humidity and unit %.

**Line 5.** The else handles the assumed voltage schema. d['mv']/1000 converts 3300 millivolts into 3.3 volts because 1000 mV = 1 V. A real gateway should explicitly check that the expected voltage keys exist.

**Line 6.** zip pairs the four canonical names with the tuple values. dict converts the pairs into a dictionary, append adds it to records.

**Lines 7–9.** DataFrame converts the records to one table. pd.Timestamp constructs the same simulated timestamp for all three rows; to_string omits the display index.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
valid=gateway.device_id.notna() & gateway.value.notna()
print("Accepted:",valid.sum(),"Rejected:",(~valid).sum())
print(gateway.loc[valid].to_json(orient="records",date_format="iso",indent=2))
assert valid.all() and gateway.loc[gateway.metric=="voltage","value"].iloc[0]==3.3
```

### Detailed explanation — Code cell 3

**Line 1.** notna identifies non-missing values in device_id and value. & combines the two Boolean Series elementwise. A valid row requires both fields.

**Line 2.** True counts as 1 in sum; valid.sum() counts accepted rows. ~valid inverts the mask and counts rejected rows.

**Line 3.** loc[valid] selects accepted rows. to_json(orient='records') emits a list of row objects rather than columns; date_format='iso' serializes timestamps as ISO-style text; indent=2 makes it readable.

**Line 4.** valid.all requires all three rows to be valid. loc selects voltage rows and the value column; iloc[0] obtains the first matching value. The check confirms 3.3 V.

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

Three heterogeneous messages become T1 temperature 29.2 C, H1 humidity 67%, and P1 voltage 3.3 V. All three are accepted. JSON is the standardized payload that another software component could consume.

## Extended practice

Add a pressure message such as {'node_id':'P2','kpa':101.3}; add an explicit branch converting kPa to Pa, and extend validation.

## Engineering limitations and deployment considerations

The final else assumes the only other schema is voltage; unknown dictionaries may raise KeyError. Validation currently tests missingness, not numeric range or authentication. The imports/plot style are shared setup and unnecessary for this non-plot experiment.


### Original experiment references

- NumPy — https://numpy.org/doc/stable/
- pandas — https://pandas.pydata.org/docs/
- Python standard library — https://docs.python.org/3/library/
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)


---

## Skill Experiment 03: Multi-Format IoT Telemetry Acquisition and Data Transformation

**Workflow:** CSV / JSON / XML / free-form log → format-specific parser → common typed table → aggregate


### Code cell 1 — Original executable Python

```python
import pandas as pd, json, io, re
import xml.etree.ElementTree as ET
csv_text="device_id,temperature\nT1,27.5\n"
json_text='{"device_id":"T2","temperature":29.1}'
xml_text="<reading><device_id>T3</device_id><temperature>31.2</temperature></reading>"
log_text="INFO device=T4 temperature=28.3C status=OK"
print(csv_text,json_text,xml_text,log_text,sep="\n")
```

### Detailed explanation — Code cell 1

**Line 1.** Imports pandas for tables, json for serialization, io for in-memory file-like streams, and re for regular expressions. No physical file or web endpoint is required.

**Line 2.** ElementTree, aliased ET, parses XML into an element hierarchy (root and child tags).

**Line 3.** csv_text holds a header and data row separated by newline escapes: T1,27.5. CSV is a delimited structured format.

**Line 4.** json_text is a JSON object encoded as a Python string. Quoted key-value pairs represent device ID T2 and numeric temperature.

**Line 5.** xml_text is XML: reading is the root and device_id and temperature are its children. Child values are read as text.

**Line 6.** log_text mimics a semi-structured human-readable log. INFO and status are extra context; device and temperature are embedded in free text.

**Line 7.** print(...,sep='\n') prints input representations on separate lines, making the different encodings visible.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
csv_row=pd.read_csv(io.StringIO(csv_text))
json_row=pd.DataFrame([json.loads(json_text)])
root=ET.fromstring(xml_text)
xml_row=pd.DataFrame([{child.tag:child.text for child in root}])
match=re.search(r"device=(\w+) temperature=([0-9.]+)C",log_text)
log_row=pd.DataFrame([{"device_id":match[1],"temperature":match[2]}])
```

### Detailed explanation — Code cell 2

**Line 1.** io.StringIO wraps csv_text as a readable text stream. pd.read_csv reads the header as column names and the single data row as values.

**Line 2.** json.loads decodes the string into a dictionary. Wrapping it in a list creates one record; pd.DataFrame converts it to a one-row table.

**Line 3.** ET.fromstring parses XML into a root element.

**Line 4.** The dictionary comprehension traverses child nodes and maps child.tag to child.text. The enclosing brackets make a list with one dictionary, yielding a one-row table.

**Line 5.** re.search finds the pattern device=(word characters) followed by temperature=(digits or decimal points) followed by C. The raw-string prefix r prevents Python from interpreting regex backslashes. Parentheses create capture groups.

**Line 6.** match[1] and match[2] extract device ID and numeric-looking text from the two groups. The extracted temperature is still a string until conversion.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
combined=pd.concat([csv_row,json_row,xml_row,log_row],ignore_index=True)
combined["temperature"]=pd.to_numeric(combined["temperature"],errors="coerce")
print(combined.to_string(index=False))
assert len(combined)==4 and combined.temperature.notna().all()
print("Mean temperature:",round(combined.temperature.mean(),2),"C")
```

### Detailed explanation — Code cell 3

**Line 1.** pd.concat stacks the four one-row tables vertically. ignore_index=True makes one new 0...3 row index.

**Line 2.** pd.to_numeric converts the mixed temperature values to a numeric dtype; errors='coerce' converts unparseable values to NaN rather than raising immediately.

**Lines 3–4.** Print the normalized records and assert exactly four rows with all four temperatures non-missing. A malformed value should make this test fail.

**Line 5.** mean computes the arithmetic average; (27.5 + 29.1 + 31.2 + 28.3)/4 = 29.025 °C. round(...,2) gives the displayed value, which can reflect floating-point rounding.

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

The four records retain their device identities after parsing. The displayed mean is 29.02 °C. The important output is a valid uniform numeric column permitting one computation across formats.

## Extended practice

Change the XML temperature to 'invalid' and inspect the NaN before the assertion. Add guard code for a log whose regex does not match.

## Engineering limitations and deployment considerations

The regex accepts multiple decimal points; numeric coercion catches those. match=None would cause an error at match[1]; production code must handle these exceptions. No real file-stream ingestion is implemented.


### Original experiment references

- pandas — https://pandas.pydata.org/docs/
- Python standard library — https://docs.python.org/3/library/
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)


---

## Skill Experiment 04: Simulation of Cloud-Based IoT Data Ingestion Architecture

**Workflow:** Synthetic telemetry → FIFO buffer → consumer batch → SQLite table → SQL aggregation


### Code cell 1 — Original executable Python

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
rng = np.random.default_rng(42)
plt.rcParams.update({"figure.figsize":(9,3.2),"figure.dpi":95,"axes.grid":True})
n = 120
t = pd.date_range("2026-01-01", periods=n, freq="min")
df = pd.DataFrame({"timestamp": t, "device_id": "sensor-01",
                   "temperature": 28 + 3*np.sin(np.arange(n)/12) + rng.normal(0,.5,n),
                   "humidity": 60 + 5*np.cos(np.arange(n)/14) + rng.normal(0,1,n)})

from queue import Queue
import sqlite3
q=Queue()
for record in df.assign(timestamp=df.timestamp.astype(str)).to_dict("records"):
    q.put(record)
print("Queued messages:",q.qsize())
```

### Detailed explanation — Code cell 1

**Line 1.** numpy is imported as np. NumPy supplies arrays, vector operations and pseudo-random generation; np is an alias, not a different library.

**Line 2.** pandas is imported as pd. A DataFrame is a table of named columns, while a Series is one indexed column. pandas helps construct, select, summarize and export sensor data.

**Line 3.** matplotlib.pyplot is imported as plt. pyplot creates figures, axes, line charts and other diagnostic plots inside the notebook.

**Line 4.** default_rng(42) creates an independent NumPy pseudo-random generator. The seed 42 makes generated values repeatable when the code and library behavior are unchanged. It does not make them physically measured values.

**Line 5.** rcParams.update changes notebook plot defaults: figure size 9 × 3.2 inches, resolution 95 dots per inch and grid lines enabled. Explicit figsize later overrides this default.

**Line 6.** n = 120 is the number of one-minute samples. This makes a two-hour synthetic sequence covering 00:00 through 01:59, with no endpoint at 02:00.

**Line 7.** pd.date_range creates 120 evenly spaced pandas timestamps starting at 2026-01-01; freq='min' means one-minute steps. These are simulated event timestamps, not execution time.

**Line 8.** pd.DataFrame builds a table from a dictionary: keys become column names and values become columns. The timestamp array gives row count; the single string sensor-01 is broadcast to all 120 rows.

**Line 9.** np.arange(n) produces integers 0...119. The sine term introduces cyclical variation about 28 °C with amplitude 3; rng.normal(0, .5, n) adds 120 independent zero-mean Gaussian perturbations with standard deviation 0.5 °C. Array addition produces one temperature per timestamp.

**Line 10.** Humidity is a similar synthetic signal around 60%, with cosine variation of amplitude 5 and Gaussian noise of standard deviation 1 percentage point. The two signals are illustrative, not a calibrated sensor relationship.

**Lines 12–13.** Queue is a Python synchronized FIFO container, while sqlite3 exposes a lightweight SQL database engine in the standard library.

**Line 14.** q=Queue() creates an empty queue. A producer adds messages and a consumer later removes them.

**Line 15.** assign creates a new table with timestamp converted to strings. to_dict('records') makes a list of dictionaries, one per row. The for loop visits each record.

**Lines 16–17.** put appends a record into the FIFO queue. qsize prints the current backlog. Here no consumer runs yet, so all 120 messages are waiting.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
received=[]
while not q.empty():
    received.append(q.get())
db=sqlite3.connect(":memory:")
pd.DataFrame(received).to_sql("telemetry",db,index=False)
```

### Detailed explanation — Code cell 2

**Line 1.** received=[] initializes the consumer's collection.

**Lines 2–3.** while not q.empty repeats until all queued items are removed. q.get removes the oldest item and returns it, and append stores it in received.

**Line 4.** sqlite3.connect(':memory:') opens a transient database in RAM; it does not create a persistent cloud database.

**Line 5.** pd.DataFrame(received) reconstructs a table from the dictionaries. to_sql creates the telemetry table; index=False prevents the pandas display index becoming a database column.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
summary=pd.read_sql_query("SELECT device_id, COUNT(*) AS records, AVG(temperature) AS mean_temp FROM telemetry GROUP BY device_id",db)
print(summary.round(3).to_string(index=False))
assert summary.records.sum()==len(df) and q.empty()
db.close()
```

### Detailed explanation — Code cell 3

**Line 1.** read_sql_query sends SQL to SQLite and converts the result to a DataFrame. SELECT chooses output columns; COUNT(*) counts all records and AVG calculates mean temperature; GROUP BY device_id gives one summary per device.

**Line 2.** round and to_string format the resulting summary.

**Line 3.** The check compares total database count to the number generated and confirms the queue is empty. Passing verifies all records in this finite batch reached storage.

**Line 4.** db.close releases the SQLite connection. Because this database is in memory, it is lost when closed.

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

120 messages are enqueued and all 120 are represented in the database summary. The observed mean is 28.528 °C. The pipeline demonstrates buffering followed by consumption; it is not actual cloud transmission.

## Extended practice

Add a second device and group by device_id. Introduce a queue maxsize and discuss what a concurrent consumer would have to do to prevent blockage.

## Engineering limitations and deployment considerations

q.empty is safe in this single-threaded finite example; concurrent producers/consumers need synchronization and blocking get/timeout or a completion sentinel. :memory: is not durable production storage.


### Original experiment references

- NumPy — https://numpy.org/doc/stable/
- pandas — https://pandas.pydata.org/docs/
- Python standard library — https://docs.python.org/3/library/
- SQLite — https://www.sqlite.org/docs.html
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)


---

## Skill Experiment 05: Performance Evaluation of Edge-to-Cloud IoT Communication

**Workflow:** Packet generator → common random loss and overhead → modeled latency & traffic → comparison


### Code cell 1 — Original executable Python

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
rng = np.random.default_rng(42)
plt.rcParams.update({"figure.figsize":(9,3.2),"figure.dpi":95,"axes.grid":True})

n=1000; bandwidth=1_000_000
sizes={"raw cloud":1500,"edge filtered":300}
lost=rng.random(n)<.03
print("Lost packets:",lost.sum())
```

### Detailed explanation — Code cell 1

**Line 1.** numpy is imported as np. NumPy supplies arrays, vector operations and pseudo-random generation; np is an alias, not a different library.

**Line 2.** pandas is imported as pd. A DataFrame is a table of named columns, while a Series is one indexed column. pandas helps construct, select, summarize and export sensor data.

**Line 3.** matplotlib.pyplot is imported as plt. pyplot creates figures, axes, line charts and other diagnostic plots inside the notebook.

**Line 4.** default_rng(42) creates an independent NumPy pseudo-random generator. The seed 42 makes generated values repeatable when the code and library behavior are unchanged. It does not make them physically measured values.

**Line 5.** rcParams.update changes notebook plot defaults: figure size 9 × 3.2 inches, resolution 95 dots per inch and grid lines enabled. Explicit figsize later overrides this default.

**Line 7.** n=1000 is the total sent packets. bandwidth=1_000_000 means one megabit per second (bits, not bytes). A semicolon separates two Python statements.

**Line 8.** sizes maps scenario names to payload sizes in bytes: raw cloud 1500 and edge filtered 300. The smaller message models edge summarization, not actual compression.

**Line 9.** rng.random(n) generates 1000 uniform values in [0,1); comparison with .03 gives a Boolean loss mask. Each simulated message has about a 3% independent drop probability.

**Line 10.** lost.sum counts True values. The fixed seed gives 30 simulated losses in this run.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
overhead=rng.uniform(8,25,n)
rows=[]
for mode,size in sizes.items():
    latency=(size*8/bandwidth*1000+overhead)[~lost]
    rows.append({"mode":mode,"mean_latency_ms":latency.mean(),"p95_ms":np.percentile(latency,95),
                 "sent_kB":n*size/1000,"loss_percent":100*lost.mean()})
report=pd.DataFrame(rows)
print(report.round(2).to_string(index=False))
```

### Detailed explanation — Code cell 2

**Line 1.** rng.uniform(8,25,n) supplies one simulated overhead value between 8 and 25 ms for every sent packet. Using the same overhead vector for both cases provides a controlled comparison.

**Lines 2–3.** rows accumulates scenario metrics. sizes.items returns each name/byte size pair.

**Line 4.** size*8 converts bytes to bits, divide by bandwidth to obtain seconds, multiply by 1000 for milliseconds; then add overhead. [~lost] selects only successfully delivered packets for latency measurement.

**Lines 5–6.** mean computes average delivered latency, percentile(...,95) estimates the value below which about 95% of delivered samples fall; n*size/1000 gives total sent traffic in decimal kB, including dropped packets. lost.mean()*100 is the observed loss percentage.

**Lines 7–8.** Convert the list of scenario dictionaries to a DataFrame and print rounded numbers.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
fig,ax=plt.subplots(1,2)
report.plot.bar(x="mode",y="mean_latency_ms",ax=ax[0],legend=False,title="Simulated latency (ms)")
report.plot.bar(x="mode",y="sent_kB",ax=ax[1],legend=False,title="Sent traffic (kB)")
plt.tight_layout(); plt.show()
assert report.sent_kB.iloc[1]<report.sent_kB.iloc[0]
```

### Detailed explanation — Code cell 3

**Line 1.** Two axes side by side provide separate comparisons for latency and traffic.

**Line 2.** report.plot.bar groups bars by mode and uses mean_latency_ms as the bar height; no legend is needed for one metric.

**Line 3.** The second bar chart displays sent_kB; distinct units justify separate axes.

**Lines 4–5.** Display the chart and assert that edge-filtered traffic (row 1) is lower than cloud raw traffic (row 0).

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

A 1500-byte packet takes 12 ms to serialize at 1 Mbps, versus 2.4 ms for 300 bytes. Mean modeled latency is 28.69 vs 19.09 ms. Traffic drops from 1500 to 300 kB (80% less); both scenarios share 3% loss. The 9.6 ms latency gap is exactly the payload transmission difference under the given model.

## Extended practice

Change bandwidth to 100000 bits/s and compute the new serialization delays manually before running. Try varying the payload size or loss probability.

## Engineering limitations and deployment considerations

All network metrics are simulated except the code's own elapsed runtime, which this experiment does not measure. There is no queueing model, protocol header overhead, retransmission, real edge computation cost, or real distributed network.


### Original experiment references

- NumPy — https://numpy.org/doc/stable/
- pandas — https://pandas.pydata.org/docs/
- Matplotlib — https://matplotlib.org/stable/
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)


---

## Skill Experiment 06: Automated Data Quality Assessment and Cleansing of IoT Telemetry

**Workflow:** Clean simulator data → injected duplicate/invalid/missing records → quality checks → clean data → visual comparison


### Code cell 1 — Original executable Python

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
rng = np.random.default_rng(42)
plt.rcParams.update({"figure.figsize":(9,3.2),"figure.dpi":95,"axes.grid":True})
n = 120
t = pd.date_range("2026-01-01", periods=n, freq="min")
df = pd.DataFrame({"timestamp": t, "device_id": "sensor-01",
                   "temperature": 28 + 3*np.sin(np.arange(n)/12) + rng.normal(0,.5,n),
                   "humidity": 60 + 5*np.cos(np.arange(n)/14) + rng.normal(0,1,n)})

raw=pd.concat([df,df.iloc[:5]],ignore_index=True)
raw.loc[8,"temperature"]=999
raw.loc[12,"humidity"]=-20
raw.loc[22,"temperature"]=np.nan
print("Raw shape:",raw.shape)
```

### Detailed explanation — Code cell 1

**Line 1.** numpy is imported as np. NumPy supplies arrays, vector operations and pseudo-random generation; np is an alias, not a different library.

**Line 2.** pandas is imported as pd. A DataFrame is a table of named columns, while a Series is one indexed column. pandas helps construct, select, summarize and export sensor data.

**Line 3.** matplotlib.pyplot is imported as plt. pyplot creates figures, axes, line charts and other diagnostic plots inside the notebook.

**Line 4.** default_rng(42) creates an independent NumPy pseudo-random generator. The seed 42 makes generated values repeatable when the code and library behavior are unchanged. It does not make them physically measured values.

**Line 5.** rcParams.update changes notebook plot defaults: figure size 9 × 3.2 inches, resolution 95 dots per inch and grid lines enabled. Explicit figsize later overrides this default.

**Line 6.** n = 120 is the number of one-minute samples. This makes a two-hour synthetic sequence covering 00:00 through 01:59, with no endpoint at 02:00.

**Line 7.** pd.date_range creates 120 evenly spaced pandas timestamps starting at 2026-01-01; freq='min' means one-minute steps. These are simulated event timestamps, not execution time.

**Line 8.** pd.DataFrame builds a table from a dictionary: keys become column names and values become columns. The timestamp array gives row count; the single string sensor-01 is broadcast to all 120 rows.

**Line 9.** np.arange(n) produces integers 0...119. The sine term introduces cyclical variation about 28 °C with amplitude 3; rng.normal(0, .5, n) adds 120 independent zero-mean Gaussian perturbations with standard deviation 0.5 °C. Array addition produces one temperature per timestamp.

**Line 10.** Humidity is a similar synthetic signal around 60%, with cosine variation of amplitude 5 and Gaussian noise of standard deviation 1 percentage point. The two signals are illustrative, not a calibrated sensor relationship.

**Line 12.** pd.concat appends a copy of the first five records to 120 original rows, intentionally producing 125 rows. ignore_index assigns fresh integer row labels.

**Lines 13–15.** loc[row,column] modifies individual cells by label. Row 8 is assigned an implausible 999 °C; row 12 humidity -20%; row 22 temperature NaN (Not a Number, used as missing value).

**Line 16.** raw.shape returns a tuple of row and column counts, here (125,4).

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
print("Duplicates:",raw.duplicated().sum())
print("Missing by field:\n",raw.isna().sum())
dedup=raw.drop_duplicates()
valid=dedup.temperature.between(-20,80) & dedup.humidity.between(0,100)
clean=dedup.loc[valid].copy()
print("Clean rows:",len(clean),"Removed:",len(raw)-len(clean))
```

### Detailed explanation — Code cell 2

**Line 1.** duplicated returns True for repeated complete rows after their first occurrence. sum counts the five duplicates.

**Line 2.** isna produces a Boolean table of missingness; sum defaults to columns, reporting missing count per field.

**Line 3.** drop_duplicates returns a table with repeated complete rows removed; it does not modify raw.

**Line 4.** between tests inclusive bounds, -20...80 for temperature and 0...100 for humidity. & combines conditions. A missing value fails the range test.

**Line 5.** loc[valid] selects only valid rows and copy creates a new independent DataFrame.

**Line 6.** Print surviving and removed record counts. Removed = len(raw)-len(clean).

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
fig, ax=plt.subplots(1,2)
ax[0].plot(raw.temperature); ax[0].set_title("Before cleaning")
ax[1].plot(clean.temperature); ax[1].set_title("After cleaning")
plt.tight_layout(); plt.show()
assert clean.temperature.between(-20,80).all() and clean.duplicated().sum()==0
```

### Detailed explanation — Code cell 3

**Line 1.** Create two separate plotting areas so an extreme value does not flatten the cleaned plot.

**Line 2.** Plot raw temperatures, including the 999 °C error. A gap appears for NaN.

**Line 3.** Plot cleaned temperatures (retains original index, so removed indices are not renumbered).

**Lines 4–5.** Show side-by-side views; assert every clean temperature is in bounds and the cleaned data contain no duplicates.

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

Raw has 125 rows, 5 duplicates and 1 missing temperature. Deduplication leaves 120 records, then 3 invalid/missing rows are excluded; 117 remain (8 removed overall). The before graph is dominated by the extreme bad reading and the after graph reveals the underlying trend.

## Extended practice

Instead of dropping missing readings, use interpolation (Experiment 7). Count invalid humidity or temperature explicitly and report rejection reasons.

## Engineering limitations and deployment considerations

Ranges are classroom assumptions rather than universal sensor limits. Duplicates are identical full rows, not duplicate device/time keys. A genuine out-of-range safety event should be investigated rather than automatically deleted.


### Original experiment references

- NumPy — https://numpy.org/doc/stable/
- pandas — https://pandas.pydata.org/docs/
- Matplotlib — https://matplotlib.org/stable/
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)


---

## Skill Experiment 07: Intelligent Missing Data Reconstruction in IoT Time-Series Streams

**Workflow:** Simulated ground truth → artificial data gaps → mean imputation vs interpolation → MAE and plots


### Code cell 1 — Original executable Python

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
rng = np.random.default_rng(42)
plt.rcParams.update({"figure.figsize":(9,3.2),"figure.dpi":95,"axes.grid":True})
n = 120
t = pd.date_range("2026-01-01", periods=n, freq="min")
df = pd.DataFrame({"timestamp": t, "device_id": "sensor-01",
                   "temperature": 28 + 3*np.sin(np.arange(n)/12) + rng.normal(0,.5,n),
                   "humidity": 60 + 5*np.cos(np.arange(n)/14) + rng.normal(0,1,n)})

truth=df.temperature.copy()
bad=truth.copy()
missing=[12,24,25,26,27,55,83]
bad.iloc[missing]=np.nan
print("Missing count:",bad.isna().sum())
```

### Detailed explanation — Code cell 1

**Line 1.** numpy is imported as np. NumPy supplies arrays, vector operations and pseudo-random generation; np is an alias, not a different library.

**Line 2.** pandas is imported as pd. A DataFrame is a table of named columns, while a Series is one indexed column. pandas helps construct, select, summarize and export sensor data.

**Line 3.** matplotlib.pyplot is imported as plt. pyplot creates figures, axes, line charts and other diagnostic plots inside the notebook.

**Line 4.** default_rng(42) creates an independent NumPy pseudo-random generator. The seed 42 makes generated values repeatable when the code and library behavior are unchanged. It does not make them physically measured values.

**Line 5.** rcParams.update changes notebook plot defaults: figure size 9 × 3.2 inches, resolution 95 dots per inch and grid lines enabled. Explicit figsize later overrides this default.

**Line 6.** n = 120 is the number of one-minute samples. This makes a two-hour synthetic sequence covering 00:00 through 01:59, with no endpoint at 02:00.

**Line 7.** pd.date_range creates 120 evenly spaced pandas timestamps starting at 2026-01-01; freq='min' means one-minute steps. These are simulated event timestamps, not execution time.

**Line 8.** pd.DataFrame builds a table from a dictionary: keys become column names and values become columns. The timestamp array gives row count; the single string sensor-01 is broadcast to all 120 rows.

**Line 9.** np.arange(n) produces integers 0...119. The sine term introduces cyclical variation about 28 °C with amplitude 3; rng.normal(0, .5, n) adds 120 independent zero-mean Gaussian perturbations with standard deviation 0.5 °C. Array addition produces one temperature per timestamp.

**Line 10.** Humidity is a similar synthetic signal around 60%, with cosine variation of amplitude 5 and Gaussian noise of standard deviation 1 percentage point. The two signals are illustrative, not a calibrated sensor relationship.

**Lines 12–13.** truth is a copied temperature Series; bad is a second independent copy. Keeping ground truth unchanged allows objective comparison after hiding values.

**Line 14.** missing contains seven zero-based sample positions, including a block of four consecutive samples.

**Lines 15–16.** iloc selects positions rather than labels; set the selected positions to NaN and count them with isna().sum().

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
mean_fill=bad.fillna(bad.mean())
linear_fill=bad.interpolate()
for name,s in [("Mean",mean_fill),("Linear",linear_fill)]:
    mae=np.abs(s.iloc[missing]-truth.iloc[missing]).mean()
    print(name,"MAE:",round(mae,3),"C")
```

### Detailed explanation — Code cell 2

**Line 1.** bad.mean ignores missing observations by default. fillna replaces every NaN with that one observed global average, producing mean_fill.

**Line 2.** interpolate() uses linear interpolation by default. Interior gaps are estimated along a straight line between the known readings on either side.

**Line 3.** Loop over pairs of display name and reconstructed Series.

**Line 4.** iloc[missing] selects only the seven hidden readings; subtract original truth at the same positions, absolute value, then mean = mean absolute reconstruction error in °C. This avoids scoring unchanged observations.

**Line 5.** round(mae,3) gives readable precision; it does not change the stored numbers.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
plt.plot(truth,label="Ground truth",alpha=.65)
plt.plot(bad,".",label="Observed")
plt.plot(linear_fill.iloc[missing],"o",label="Linear estimate")
plt.plot(mean_fill.iloc[missing],"x",label="Mean estimate")
plt.legend(); plt.xlabel("Minute"); plt.ylabel("Temperature (C)"); plt.show()
assert mean_fill.notna().all() and linear_fill.notna().all()
```

### Detailed explanation — Code cell 3

**Lines 1–2.** Plot the unhidden true signal with mild transparency, then plot observed data as points; the missing positions have no observed dots.

**Lines 3–4.** Select the filled values only at the missing sample indices and use circle/cross markers for interpolation and mean estimates.

**Line 5.** Label sample time and physical temperature; legend identifies the curves.

**Line 6.** assert both reconstructed Series have no remaining missing data.

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

Seven values are hidden. Mean imputation MAE ≈ 2.192 °C; interpolation MAE ≈ 0.199 °C on these hidden points. Lower MAE is better here because it measures distance from the known synthetic truth. The method comparison is not proof that linear interpolation always wins.

## Extended practice

Hide 20 consecutive samples or change the sinusoid frequency. Explain why filling with the global mean may underestimate peaks. Test forward-fill for online streaming.

## Engineering limitations and deployment considerations

Linear interpolation generally uses a later known reading, so it introduces look-ahead for real-time prediction unless delayed processing is allowed. Edge gaps behave differently. The known true values are available only because this is a synthetic experiment.


### Original experiment references

- NumPy — https://numpy.org/doc/stable/
- pandas — https://pandas.pydata.org/docs/
- Matplotlib — https://matplotlib.org/stable/
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)


---

## Skill Experiment 08: Statistical Anomaly Detection in Multivariate IoT Sensor Networks

**Workflow:** Inject extreme values → per-feature Z-score and IQR thresholds → row-level anomaly labels → chart


### Code cell 1 — Original executable Python

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
rng = np.random.default_rng(42)
plt.rcParams.update({"figure.figsize":(9,3.2),"figure.dpi":95,"axes.grid":True})
n = 120
t = pd.date_range("2026-01-01", periods=n, freq="min")
df = pd.DataFrame({"timestamp": t, "device_id": "sensor-01",
                   "temperature": 28 + 3*np.sin(np.arange(n)/12) + rng.normal(0,.5,n),
                   "humidity": 60 + 5*np.cos(np.arange(n)/14) + rng.normal(0,1,n)})

df.loc[25,"temperature"]=55
df.loc[80,"humidity"]=95
features=["temperature","humidity"]
print(df.loc[[25,80],features])
```

### Detailed explanation — Code cell 1

**Line 1.** numpy is imported as np. NumPy supplies arrays, vector operations and pseudo-random generation; np is an alias, not a different library.

**Line 2.** pandas is imported as pd. A DataFrame is a table of named columns, while a Series is one indexed column. pandas helps construct, select, summarize and export sensor data.

**Line 3.** matplotlib.pyplot is imported as plt. pyplot creates figures, axes, line charts and other diagnostic plots inside the notebook.

**Line 4.** default_rng(42) creates an independent NumPy pseudo-random generator. The seed 42 makes generated values repeatable when the code and library behavior are unchanged. It does not make them physically measured values.

**Line 5.** rcParams.update changes notebook plot defaults: figure size 9 × 3.2 inches, resolution 95 dots per inch and grid lines enabled. Explicit figsize later overrides this default.

**Line 6.** n = 120 is the number of one-minute samples. This makes a two-hour synthetic sequence covering 00:00 through 01:59, with no endpoint at 02:00.

**Line 7.** pd.date_range creates 120 evenly spaced pandas timestamps starting at 2026-01-01; freq='min' means one-minute steps. These are simulated event timestamps, not execution time.

**Line 8.** pd.DataFrame builds a table from a dictionary: keys become column names and values become columns. The timestamp array gives row count; the single string sensor-01 is broadcast to all 120 rows.

**Line 9.** np.arange(n) produces integers 0...119. The sine term introduces cyclical variation about 28 °C with amplitude 3; rng.normal(0, .5, n) adds 120 independent zero-mean Gaussian perturbations with standard deviation 0.5 °C. Array addition produces one temperature per timestamp.

**Line 10.** Humidity is a similar synthetic signal around 60%, with cosine variation of amplitude 5 and Gaussian noise of standard deviation 1 percentage point. The two signals are illustrative, not a calibrated sensor relationship.

**Lines 12–13.** loc injects a known 55 °C reading at sample 25 and 95% humidity at sample 80; these are artificial extremes relative to the simulated base distribution.

**Lines 14–15.** features identifies the two columns to analyze; loc selects the exact injected rows and both features for display.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
x=df[features]
z=(x-x.mean())/x.std(ddof=0)
q1=x.quantile(.25); q3=x.quantile(.75); iqr=q3-q1
df["z_alert"]=(z.abs()>3).any(axis=1)
df["iqr_alert"]=((x<q1-1.5*iqr)|(x>q3+1.5*iqr)).any(axis=1)
print(df.loc[df.z_alert|df.iqr_alert,features+["z_alert","iqr_alert"]].round(2))
```

### Detailed explanation — Code cell 2

**Line 1.** x is the selected 120×2 numeric feature table.

**Line 2.** For each feature, subtract its mean and divide by population standard deviation (ddof=0). A Z-score measures distance from the feature's average in standard-deviation units.

**Line 3.** quantile(.25) and quantile(.75) calculate Q1 and Q3 separately for each feature. iqr=Q3−Q1 describes spread of the middle 50% of values.

**Line 4.** abs()>3 flags extreme magnitude in either direction. any(axis=1) reduces the feature flags to one True/False per row if at least one feature passes the threshold.

**Line 5.** Compare every value to lower Q1−1.5×IQR and upper Q3+1.5×IQR fences. | is elementwise OR, and any(axis=1) yields a row-level IQR alert.

**Line 6.** Select rows where either method fires; show raw sensor values and both flags.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
fig,axes=plt.subplots(1,2,figsize=(10,3))
for ax,c in zip(axes,features):
    ax.plot(df[c]); ax.scatter(df.index[df.iqr_alert],df.loc[df.iqr_alert,c],color="crimson",label="IQR row alert")
    ax.set_title(c); ax.legend()
plt.tight_layout(); plt.show()
assert df.iqr_alert.iloc[[25,80]].all()
```

### Detailed explanation — Code cell 3

**Lines 1–2.** Make two charts and pair each axis with a sensor feature.

**Line 3.** Plot the feature against sample index. scatter overlays the indices with row-level IQR alerts; both plots mark those rows, even if only the other feature caused the alert.

**Lines 4–5.** Set feature title and legend and display charts.

**Line 6.** Confirm the IQR method flags both deliberately injected rows. This assertion does not evaluate false positives.

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

Both methods flagged samples 25 and 80 in the stored run. Example: row 25 temperature 55 °C is high relative to the 28–31 °C typical series; row 80 humidity 95% is far above the normal range. The charts highlight alerted timestamps, not the causal sensor in every panel.

## Extended practice

Lower Z-score threshold to 2; count alerts that are not in {25,80}. Try a slowly drifting sensor rather than spikes.

## Engineering limitations and deployment considerations

Z-score is sensitive to extreme values and assumes nonzero dispersion; constant columns divide by zero. IQR is robust to some extremes but may flag genuine events. This is independent per-feature thresholding, not modeling multivariate covariance.


### Original experiment references

- NumPy — https://numpy.org/doc/stable/
- pandas — https://pandas.pydata.org/docs/
- Matplotlib — https://matplotlib.org/stable/
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)


---

## Skill Experiment 09: Noise Suppression and Signal Enhancement in IoT Sensor Data

**Workflow:** Known clean waveform + noise + spikes → causal moving mean and median → MAE vs clean signal


### Code cell 1 — Original executable Python

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
rng = np.random.default_rng(42)
plt.rcParams.update({"figure.figsize":(9,3.2),"figure.dpi":95,"axes.grid":True})

n=160
clean=30+3*np.sin(np.arange(n)/15)
noisy=clean+rng.normal(0,.8,n)
noisy[[35,90,120]]+=9
signal=pd.Series(noisy)
```

### Detailed explanation — Code cell 1

**Line 1.** numpy is imported as np. NumPy supplies arrays, vector operations and pseudo-random generation; np is an alias, not a different library.

**Line 2.** pandas is imported as pd. A DataFrame is a table of named columns, while a Series is one indexed column. pandas helps construct, select, summarize and export sensor data.

**Line 3.** matplotlib.pyplot is imported as plt. pyplot creates figures, axes, line charts and other diagnostic plots inside the notebook.

**Line 4.** default_rng(42) creates an independent NumPy pseudo-random generator. The seed 42 makes generated values repeatable when the code and library behavior are unchanged. It does not make them physically measured values.

**Line 5.** rcParams.update changes notebook plot defaults: figure size 9 × 3.2 inches, resolution 95 dots per inch and grid lines enabled. Explicit figsize later overrides this default.

**Line 7.** n=160 controls signal length.

**Line 8.** Generate a noise-free baseline 30+3*sin(i/15); np.arange(n) provides sample positions.

**Line 9.** Add independent Gaussian noise with standard deviation 0.8 to model imperfect readings.

**Line 10.** At the three selected integer positions 35,90,120 add 9 degrees, creating impulsive spikes. += modifies those array elements in place.

**Line 11.** pd.Series converts the NumPy array to an indexed pandas signal that supports rolling windows.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
mean_f=signal.rolling(5,min_periods=1).mean()
median_f=signal.rolling(5,min_periods=1).median()
for name,s in [("Raw",signal),("Mean",mean_f),("Median",median_f)]:
    print(name,"MAE=",round(np.mean(np.abs(s-clean)),3))
```

### Detailed explanation — Code cell 2

**Line 1.** rolling(5,min_periods=1).mean computes the mean of current and up to four previous samples. The first four positions use shorter windows, so outputs exist from the first sample.

**Line 2.** rolling(...).median calculates the median of the same trailing window. The median suppresses an isolated high spike when most of the window is normal.

**Lines 3–4.** Loop over raw, mean filter and median filter Series. Subtract the known clean array, take absolute errors and average all 160 positions to obtain MAE.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
plt.plot(clean,label="True signal",linewidth=2)
plt.plot(noisy,label="Noisy",alpha=.35)
plt.plot(mean_f,label="Moving average")
plt.plot(median_f,label="Rolling median")
plt.legend(ncol=2); plt.xlabel("Sample"); plt.ylabel("Temperature (C)"); plt.show()
```

### Detailed explanation — Code cell 3

**Lines 1–4.** Plot true signal, noisy signal (transparent), moving-average estimate and rolling median. Each plot uses common sample index; line labels distinguish the methods.

**Line 5.** Place the legend in two columns, label axes and display comparison.

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

Raw MAE 0.716, mean-filter MAE 0.530, median-filter MAE 0.395 in the stored run. Median has lower error for these isolated spikes, while smoothing can introduce lag because both filters use past observations. A high isolated spike contributes less to a median than to an arithmetic average.

## Extended practice

Change window size from 5 to 15; measure MAE and inspect lag around peaks. Test continuous spike bursts longer than half the window.

## Engineering limitations and deployment considerations

Filtering does not reconstruct the true waveform perfectly. Do not blindly filter genuine sudden safety-critical changes. With min_periods=1 the early estimates have different effective window lengths.


### Original experiment references

- NumPy — https://numpy.org/doc/stable/
- pandas — https://pandas.pydata.org/docs/
- Matplotlib — https://matplotlib.org/stable/
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)


---

## Skill Experiment 10: Adaptive Normalization and Standardization of IoT Telemetry

**Workflow:** Different sensor scales → fit scalers on first 96 rows → transform all 120 rows → verify and compare


### Code cell 1 — Original executable Python

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
rng = np.random.default_rng(42)
plt.rcParams.update({"figure.figsize":(9,3.2),"figure.dpi":95,"axes.grid":True})
n = 120
t = pd.date_range("2026-01-01", periods=n, freq="min")
df = pd.DataFrame({"timestamp": t, "device_id": "sensor-01",
                   "temperature": 28 + 3*np.sin(np.arange(n)/12) + rng.normal(0,.5,n),
                   "humidity": 60 + 5*np.cos(np.arange(n)/14) + rng.normal(0,1,n)})

df["pressure"]=1013+rng.normal(0,1,n)
X=df[["temperature","humidity","pressure"]]
print(X.describe().round(2))
```

### Detailed explanation — Code cell 1

**Line 1.** numpy is imported as np. NumPy supplies arrays, vector operations and pseudo-random generation; np is an alias, not a different library.

**Line 2.** pandas is imported as pd. A DataFrame is a table of named columns, while a Series is one indexed column. pandas helps construct, select, summarize and export sensor data.

**Line 3.** matplotlib.pyplot is imported as plt. pyplot creates figures, axes, line charts and other diagnostic plots inside the notebook.

**Line 4.** default_rng(42) creates an independent NumPy pseudo-random generator. The seed 42 makes generated values repeatable when the code and library behavior are unchanged. It does not make them physically measured values.

**Line 5.** rcParams.update changes notebook plot defaults: figure size 9 × 3.2 inches, resolution 95 dots per inch and grid lines enabled. Explicit figsize later overrides this default.

**Line 6.** n = 120 is the number of one-minute samples. This makes a two-hour synthetic sequence covering 00:00 through 01:59, with no endpoint at 02:00.

**Line 7.** pd.date_range creates 120 evenly spaced pandas timestamps starting at 2026-01-01; freq='min' means one-minute steps. These are simulated event timestamps, not execution time.

**Line 8.** pd.DataFrame builds a table from a dictionary: keys become column names and values become columns. The timestamp array gives row count; the single string sensor-01 is broadcast to all 120 rows.

**Line 9.** np.arange(n) produces integers 0...119. The sine term introduces cyclical variation about 28 °C with amplitude 3; rng.normal(0, .5, n) adds 120 independent zero-mean Gaussian perturbations with standard deviation 0.5 °C. Array addition produces one temperature per timestamp.

**Line 10.** Humidity is a similar synthetic signal around 60%, with cosine variation of amplitude 5 and Gaussian noise of standard deviation 1 percentage point. The two signals are illustrative, not a calibrated sensor relationship.

**Line 12.** Add simulated pressure around 1013 hPa with noise standard deviation 1. This feature has a very different raw magnitude than temperature and humidity.

**Lines 13–14.** X selects the three numeric features. describe summarizes their original ranges; comparison shows why scale-sensitive algorithms might require normalization.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
from sklearn.preprocessing import MinMaxScaler, StandardScaler
train=X.iloc[:96]
mm=MinMaxScaler().fit(train)
ss=StandardScaler().fit(train)
normalized=pd.DataFrame(mm.transform(X),columns=X.columns)
standardized=pd.DataFrame(ss.transform(X),columns=X.columns)
print("Fitting subset normalized bounds:\n",normalized.iloc[:96].agg(["min","max"]).round(4))
print("Fitting subset standardized means/std:\n",standardized.iloc[:96].agg(["mean","std"]).round(4))
```

### Detailed explanation — Code cell 2

**Line 1.** Import two preprocessing estimators from scikit-learn.

**Line 2.** iloc[:96] selects the first 96 observations (80% of 120); remaining 24 are held out from fitting, so future data statistics cannot influence the scaler.

**Line 3.** MinMaxScaler.fit learns column-wise training minimum and maximum. transform applies (x−min)/(max−min) for the default output interval [0,1].

**Line 4.** StandardScaler.fit learns each training feature's mean and population standard deviation; it transforms x to (x−mean)/std.

**Lines 5–6.** transform applies each fitted scaler to all 120 original records. Wrap each returned NumPy matrix as DataFrame and retain original feature names.

**Line 7.** Check the training subset of min-max transformed data: agg(['min','max']) computes extrema by column.

**Line 8.** Check training means and pandas std. pandas uses sample std (ddof=1) by default, while StandardScaler fits population variance, so printed std is around 1.0052 for n=96, not exactly 1.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
fig,ax=plt.subplots(1,2,figsize=(10,3))
normalized.plot(ax=ax[0],title="Min-Max")
standardized.plot(ax=ax[1],title="Z-score")
plt.tight_layout(); plt.show()
assert np.allclose(standardized.iloc[:96].mean(),0,atol=1e-8)
```

### Detailed explanation — Code cell 3

**Lines 1–3.** Create two axes and draw all three scaled feature trajectories side by side, one min-max and one standardized.

**Line 4.** Layout and display.

**Line 5.** np.allclose compares all three fitted-subset transformed means to zero with absolute tolerance 1e−8, accommodating floating-point rounding.

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

Training min/max are 0 and 1; standardized training means are approximately 0. The displayed sample std 1.0052 equals approximately sqrt(96/95), due to different variance conventions. Test values may exceed [0,1] if outside the fitted training extrema.

## Extended practice

Inject an extreme value into the held-out last 24 records and observe the scaled result; do not refit using that value.

## Engineering limitations and deployment considerations

Scaling is not universally beneficial: trees often need less feature scaling than distance-based models. No model is fitted in this lab; only scaling is demonstrated.


### Original experiment references

- NumPy — https://numpy.org/doc/stable/
- pandas — https://pandas.pydata.org/docs/
- Matplotlib — https://matplotlib.org/stable/
- scikit-learn — https://scikit-learn.org/stable/
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)


---

## Skill Experiment 11: Temporal Feature Engineering for Intelligent IoT Analytics

**Workflow:** Timestamped data → causal lag, rolling mean/std, first difference, hour → clean feature matrix → plot


### Code cell 1 — Original executable Python

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
rng = np.random.default_rng(42)
plt.rcParams.update({"figure.figsize":(9,3.2),"figure.dpi":95,"axes.grid":True})
n = 120
t = pd.date_range("2026-01-01", periods=n, freq="min")
df = pd.DataFrame({"timestamp": t, "device_id": "sensor-01",
                   "temperature": 28 + 3*np.sin(np.arange(n)/12) + rng.normal(0,.5,n),
                   "humidity": 60 + 5*np.cos(np.arange(n)/14) + rng.normal(0,1,n)})

print(df.head(3).round(2).to_string(index=False))
```

### Detailed explanation — Code cell 1

**Line 1.** numpy is imported as np. NumPy supplies arrays, vector operations and pseudo-random generation; np is an alias, not a different library.

**Line 2.** pandas is imported as pd. A DataFrame is a table of named columns, while a Series is one indexed column. pandas helps construct, select, summarize and export sensor data.

**Line 3.** matplotlib.pyplot is imported as plt. pyplot creates figures, axes, line charts and other diagnostic plots inside the notebook.

**Line 4.** default_rng(42) creates an independent NumPy pseudo-random generator. The seed 42 makes generated values repeatable when the code and library behavior are unchanged. It does not make them physically measured values.

**Line 5.** rcParams.update changes notebook plot defaults: figure size 9 × 3.2 inches, resolution 95 dots per inch and grid lines enabled. Explicit figsize later overrides this default.

**Line 6.** n = 120 is the number of one-minute samples. This makes a two-hour synthetic sequence covering 00:00 through 01:59, with no endpoint at 02:00.

**Line 7.** pd.date_range creates 120 evenly spaced pandas timestamps starting at 2026-01-01; freq='min' means one-minute steps. These are simulated event timestamps, not execution time.

**Line 8.** pd.DataFrame builds a table from a dictionary: keys become column names and values become columns. The timestamp array gives row count; the single string sensor-01 is broadcast to all 120 rows.

**Line 9.** np.arange(n) produces integers 0...119. The sine term introduces cyclical variation about 28 °C with amplitude 3; rng.normal(0, .5, n) adds 120 independent zero-mean Gaussian perturbations with standard deviation 0.5 °C. Array addition produces one temperature per timestamp.

**Line 10.** Humidity is a similar synthetic signal around 60%, with cosine variation of amplitude 5 and Gaussian noise of standard deviation 1 percentage point. The two signals are illustrative, not a calibrated sensor relationship.

**Line 12.** head(3) displays the first three raw records before feature extraction; round(2) is only display formatting.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
f=df.copy()
f["temp_lag1"]=f.temperature.shift(1)
f["temp_mean5"]=f.temperature.rolling(5).mean()
f["temp_std5"]=f.temperature.rolling(5).std()
f["temp_delta"]=f.temperature.diff()
f["hour"]=f.timestamp.dt.hour
ready=f.dropna().reset_index(drop=True)
print(ready.head().round(3).to_string(index=False))
print("Warm-up records removed:",len(f)-len(ready))
```

### Detailed explanation — Code cell 2

**Line 1.** Copy df so new engineered columns do not modify original telemetry.

**Line 2.** shift(1) places the previous temperature on the current row, giving a one-sample lag. The first lag is NaN because no previous value exists.

**Line 3.** rolling(5).mean averages current and four previous readings; default min_periods is window size 5, so first four outputs are missing.

**Line 4.** rolling(5).std computes sample standard deviation within the same five-sample past window, describing local variability.

**Line 5.** diff calculates current temperature minus previous temperature; negative values represent decreases. The initial row cannot be differenced.

**Line 6.** The .dt accessor extracts the hour field from datetime values, useful as time-of-day feature.

**Line 7.** dropna removes all rows containing any NaN so all engineered features are valid. reset_index(drop=True) renumbers the remaining records.

**Lines 8–9.** Print the ready feature matrix preview and the number of discarded warm-up records.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
fig,ax=plt.subplots(2,1,figsize=(9,5))
ax[0].plot(f.temperature,label="Raw"); ax[0].plot(f.temp_mean5,label="Rolling mean"); ax[0].legend()
ax[1].plot(f.temp_std5,color="darkorange"); ax[1].set_title("Rolling temperature variability")
plt.tight_layout(); plt.show()
assert len(ready)==116
```

### Detailed explanation — Code cell 3

**Line 1.** Two plots vertically stacked allow comparison of raw/mean and variability separately.

**Line 2.** Plot raw temperature and the rolling mean on the first axis; legend distinguishes them.

**Line 3.** Plot sample rolling standard deviation on the second axis; high values indicate greater local variation.

**Lines 4–5.** Show the figure and check 120−4=116 usable rows; this is the expected warm-up loss for a 5-sample window.

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

The feature matrix contains nine columns: original time, ID, temperature, humidity, plus lag, mean, standard deviation, delta and hour. Initial four rows are dropped, leaving 116. At 00:04 the lag is about 29.212 °C, temperature 28.006 °C and change −1.206 °C.

## Extended practice

Add a 10-minute trailing max and humidity lag; predict which warm-up rows will be dropped. For multiple sensors, group by device before shifting or rolling.

## Engineering limitations and deployment considerations

The current data contain one sensor only; ungrouped rolling would mix devices if the table had interleaved sensors. Ensure event-time ordering and no future values are used in forecasting features.


### Original experiment references

- NumPy — https://numpy.org/doc/stable/
- pandas — https://pandas.pydata.org/docs/
- Matplotlib — https://matplotlib.org/stable/
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)


---

## Skill Experiment 12: Simulation of an AWS-Style Cloud IoT Analytics Pipeline

**Workflow:** Virtual sensor → JSON messages → validation/transformation → SQL storage → analytics


### Code cell 1 — Original executable Python

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
rng = np.random.default_rng(42)
plt.rcParams.update({"figure.figsize":(9,3.2),"figure.dpi":95,"axes.grid":True})
n = 120
t = pd.date_range("2026-01-01", periods=n, freq="min")
df = pd.DataFrame({"timestamp": t, "device_id": "sensor-01",
                   "temperature": 28 + 3*np.sin(np.arange(n)/12) + rng.normal(0,.5,n),
                   "humidity": 60 + 5*np.cos(np.arange(n)/14) + rng.normal(0,1,n)})

import json, sqlite3
raw=[json.dumps({"topic":"factory/telemetry","device":r.device_id,"temp_c":r.temperature,
                 "timestamp":str(r.timestamp)}) for r in df.itertuples()]
print(raw[0])
```

### Detailed explanation — Code cell 1

**Line 1.** numpy is imported as np. NumPy supplies arrays, vector operations and pseudo-random generation; np is an alias, not a different library.

**Line 2.** pandas is imported as pd. A DataFrame is a table of named columns, while a Series is one indexed column. pandas helps construct, select, summarize and export sensor data.

**Line 3.** matplotlib.pyplot is imported as plt. pyplot creates figures, axes, line charts and other diagnostic plots inside the notebook.

**Line 4.** default_rng(42) creates an independent NumPy pseudo-random generator. The seed 42 makes generated values repeatable when the code and library behavior are unchanged. It does not make them physically measured values.

**Line 5.** rcParams.update changes notebook plot defaults: figure size 9 × 3.2 inches, resolution 95 dots per inch and grid lines enabled. Explicit figsize later overrides this default.

**Line 6.** n = 120 is the number of one-minute samples. This makes a two-hour synthetic sequence covering 00:00 through 01:59, with no endpoint at 02:00.

**Line 7.** pd.date_range creates 120 evenly spaced pandas timestamps starting at 2026-01-01; freq='min' means one-minute steps. These are simulated event timestamps, not execution time.

**Line 8.** pd.DataFrame builds a table from a dictionary: keys become column names and values become columns. The timestamp array gives row count; the single string sensor-01 is broadcast to all 120 rows.

**Line 9.** np.arange(n) produces integers 0...119. The sine term introduces cyclical variation about 28 °C with amplitude 3; rng.normal(0, .5, n) adds 120 independent zero-mean Gaussian perturbations with standard deviation 0.5 °C. Array addition produces one temperature per timestamp.

**Line 10.** Humidity is a similar synthetic signal around 60%, with cosine variation of amplitude 5 and Gaussian noise of standard deviation 1 percentage point. The two signals are illustrative, not a calibrated sensor relationship.

**Line 12.** json encodes and decodes messages; sqlite3 implements a relational database without a server.

**Lines 13–14.** The list comprehension iterates over named tuples from df.itertuples(). Each reading becomes a JSON string containing a topic, device, Celsius value and timestamp. Converting the timestamp to str makes it JSON serializable.

**Line 15.** Print the first serialized message to inspect the schema.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
transformed=[]
for message in raw:
    m=json.loads(message)
    if -20<=m["temp_c"]<=80:
        transformed.append({"device":m["device"],"time":m["timestamp"],"temp_c":m["temp_c"],"temp_f":m["temp_c"]*9/5+32})
db=sqlite3.connect(":memory:")
pd.DataFrame(transformed).to_sql("processed",db,index=False)
```

### Detailed explanation — Code cell 2

**Line 1.** Create an initially empty list for accepted, transformed records.

**Lines 2–3.** Visit each raw message and parse JSON into a Python dictionary.

**Line 4.** Accept readings in the inclusive plausible interval −20 to 80 °C; other values are excluded.

**Line 5.** Rename fields and calculate Fahrenheit using F = C × 9/5 + 32; append the result rather than altering the original message.

**Lines 6–7.** Open an in-memory SQLite database and write the list as table processed, omitting the pandas index.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
summary=pd.read_sql_query("SELECT device, COUNT(*) as messages, AVG(temp_c) as avg_c FROM processed GROUP BY device",db)
print(summary.round(2).to_string(index=False))
table=pd.read_sql_query("SELECT * FROM processed",db)
plt.plot(table.temp_c,label="Celsius"); plt.xlabel("Sample"); plt.ylabel("Temperature (C)"); plt.legend(); plt.show()
assert len(table)==len(raw); db.close()
```

### Detailed explanation — Code cell 3

**Line 1.** SQL GROUP BY device computes the count of accepted rows and the mean Celsius reading per device. Aliases messages and avg_c make results readable.

**Lines 2–3.** Show rounded summary values and retrieve the entire processed table.

**Line 4.** Plot the original Celsius signal against sample index with labels and legend.

**Line 5.** Check that all generated messages passed validation, then close the connection; the memory database is gone.

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

The original run accepted 120 readings from sensor-01, averaging about 28.53 °C. Each accepted JSON message now has both Celsius and Fahrenheit values.

## Extended practice

Insert a raw message with temp_c=100 and update the assertion to expect one rejected message; add a rejection counter.

## Engineering limitations and deployment considerations

This is a local model of ingestion, transformation and storage, not a call to a managed AWS service. Malformed JSON or missing keys would raise errors; a real pipeline needs validation and failure handling.


### Original experiment references

- NumPy — https://numpy.org/doc/stable/
- pandas — https://pandas.pydata.org/docs/
- Matplotlib — https://matplotlib.org/stable/
- Python standard library — https://docs.python.org/3/library/
- SQLite — https://www.sqlite.org/docs.html
- AWS retired service reference — https://docs.aws.amazon.com/general/latest/gr/full_shutdown_services.html
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)


---

## Skill Experiment 13: Virtual Implementation of Azure IoT Hub Device Management Architecture

**Workflow:** Device registry → message authentication proxy → status check → type-specific routes


### Code cell 1 — Original executable Python

```python
import pandas as pd
registry={"T1":{"enabled":True,"type":"temperature"},"H1":{"enabled":True,"type":"humidity"},
          "P1":{"enabled":False,"type":"pressure"}}
messages=[{"device":"T1","value":29},{"device":"H1","value":63},{"device":"P1","value":1013},{"device":"X1","value":10}]
print("Registry:",registry)
```

### Detailed explanation — Code cell 1

**Line 1.** Import pandas to summarize routing decisions in a structured table.

**Lines 2–3.** A nested dictionary maps each device ID to its type and enabled flag. T1 and H1 are enabled; registered P1 is disabled.

**Line 4.** Create example messages from two enabled devices, a disabled device, and an unknown device X1.

**Line 5.** Print the registry to inspect the configured identities and status.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
routes={"temperature":[],"humidity":[],"pressure":[]}
rejected=[]
for m in messages:
    d=registry.get(m["device"])
    if not d or not d["enabled"]: rejected.append(m)
    else: routes[d["type"]].append(m)
print("Routes:",routes)
print("Rejected:",rejected)
```

### Detailed explanation — Code cell 2

**Lines 1–2.** Initialize one list for each telemetry type plus a separate list for rejected messages.

**Lines 3–4.** Loop over messages; registry.get returns the matching record or None for an unregistered ID.

**Line 5.** Short-circuit OR ensures d['enabled'] is not evaluated if d is None. Unknown or disabled devices are rejected.

**Line 6.** For an enabled device, look up its configured type and append the message to that type's route.

**Lines 7–8.** Print accepted routing lists and rejected records to audit decisions.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
report=pd.DataFrame({"route":list(routes)+["rejected"],"messages":[len(v) for v in routes.values()]+[len(rejected)]})
print(report.to_string(index=False))
assert len(rejected)==2 and sum(map(len,routes.values()))==2
```

### Detailed explanation — Code cell 3

**Line 1.** Build a reporting DataFrame from route names and list lengths, adding the rejection category.

**Line 2.** Print the message count without the index.

**Line 3.** Assert exactly two rejected messages and two routed ones. map(len, routes.values()) measures each route.

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

T1 and H1 each contribute one accepted reading, pressure has zero, and P1 and X1 are rejected. This demonstrates registry-based routing and device disabling.

## Extended practice

Enable P1 and confirm that pressure receives one message. Add a new enabled device with a known type.

## Engineering limitations and deployment considerations

An ID alone is not authentication: an attacker could claim an enabled ID. This emulates Azure-style registry/routing on Python collections, not an Azure endpoint or cryptographic identity check.


### Original experiment references

- pandas — https://pandas.pydata.org/docs/
- Python standard library — https://docs.python.org/3/library/
- Azure IoT Hub overview — https://learn.microsoft.com/en-us/azure/iot-hub/iot-concepts-and-iot-hub/
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)


---

## Skill Experiment 14: Simulation of Google Cloud Pub/Sub-Based IoT Analytics

**Workflow:** Publisher → two independent subscription queues → all-event dashboard and threshold alert consumer


### Code cell 1 — Original executable Python

```python
from queue import Queue
import pandas as pd
subscriptions={"dashboard":Queue(),"alerts":Queue()}
def publish(message):
    for q in subscriptions.values():
        q.put(dict(message))
for i, value in enumerate([25,28,37,31,39]):
    publish({"id":i,"temperature":value})
print("Backlogs:",{k:q.qsize() for k,q in subscriptions.items()})
```

### Detailed explanation — Code cell 1

**Line 1.** Queue implements a first-in, first-out message container; put adds an item and get removes one.

**Line 2.** pandas provides the output table.

**Line 3.** Create two separate queues so each subscriber has an independent backlog.

**Lines 4–6.** publish is a function that iterates over subscriptions. dict(message) creates a shallow copy before putting the record into each queue, avoiding sharing the outer dictionary.

**Lines 7–8.** enumerate assigns event IDs 0–4 to five temperature readings; publish sends each record to both subscribers.

**Line 9.** A dictionary comprehension reports the approximate current size of each queue.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
def drain(q):
    records=[]
    while not q.empty(): records.append(q.get())
    return records
dashboard=pd.DataFrame(drain(subscriptions["dashboard"]))
alerts=[m for m in drain(subscriptions["alerts"]) if m["temperature"]>35]
print("Dashboard events:\n",dashboard.to_string(index=False))
print("Alert events:",alerts)
```

### Detailed explanation — Code cell 2

**Lines 1–4.** drain repeatedly removes records until the queue is empty and returns them in FIFO order. This single-threaded lab avoids concurrent changes between empty and get.

**Line 5.** Convert the dashboard subscription's five records into a DataFrame.

**Line 6.** Independently drain the alerts subscription and retain only temperatures strictly greater than 35 °C.

**Lines 7–8.** Print the complete dashboard table and the selected alert records.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
assert len(dashboard)==5 and len(alerts)==2
print("Subscription fan-out verified; dashboard rows:",len(dashboard),"; alerts:",len(alerts))
```

### Detailed explanation — Code cell 3

**Line 1.** Test the expected fan-out and threshold filter: five dashboard readings, two alerts.

**Line 2.** Display the verified counts.

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

Each subscriber initially receives five messages. Events 2 and 4 (37 and 39 °C) trigger the rule. Consumption of one queue does not remove data from the other.

## Extended practice

Add a third subscriber for storage, or change the alert threshold to 30 and calculate the new count.

## Engineering limitations and deployment considerations

This is local queue fan-out, not Google Cloud Pub/Sub. Queues do not persist messages or implement managed acknowledgements, delivery retries, or distributed ordering guarantees.


### Original experiment references

- pandas — https://pandas.pydata.org/docs/
- Python standard library — https://docs.python.org/3/library/
- Google Cloud Pub/Sub docs — https://cloud.google.com/pubsub/docs/overview
- IoT Core discontinuation notice — https://cloud.google.com/terms/services/index-20230727
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)


---

## Skill Experiment 15: Design of a Cloud-Style Time-Series Database for IoT Monitoring

**Workflow:** Two virtual sensor streams → indexed SQLite telemetry table → filtering and hourly aggregation


### Code cell 1 — Original executable Python

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
rng = np.random.default_rng(42)
plt.rcParams.update({"figure.figsize":(9,3.2),"figure.dpi":95,"axes.grid":True})
n = 120
t = pd.date_range("2026-01-01", periods=n, freq="min")
df = pd.DataFrame({"timestamp": t, "device_id": "sensor-01",
                   "temperature": 28 + 3*np.sin(np.arange(n)/12) + rng.normal(0,.5,n),
                   "humidity": 60 + 5*np.cos(np.arange(n)/14) + rng.normal(0,1,n)})

import sqlite3
other=df.copy(); other.device_id="sensor-02"; other.temperature+=2
combined=pd.concat([df,other],ignore_index=True)
db=sqlite3.connect(":memory:")
combined.assign(timestamp=combined.timestamp.astype(str)).to_sql("telemetry",db,index=False)
db.execute("CREATE INDEX idx_device_time ON telemetry(device_id,timestamp)")
print("Records:",len(combined))
```

### Detailed explanation — Code cell 1

**Line 1.** numpy is imported as np. NumPy supplies arrays, vector operations and pseudo-random generation; np is an alias, not a different library.

**Line 2.** pandas is imported as pd. A DataFrame is a table of named columns, while a Series is one indexed column. pandas helps construct, select, summarize and export sensor data.

**Line 3.** matplotlib.pyplot is imported as plt. pyplot creates figures, axes, line charts and other diagnostic plots inside the notebook.

**Line 4.** default_rng(42) creates an independent NumPy pseudo-random generator. The seed 42 makes generated values repeatable when the code and library behavior are unchanged. It does not make them physically measured values.

**Line 5.** rcParams.update changes notebook plot defaults: figure size 9 × 3.2 inches, resolution 95 dots per inch and grid lines enabled. Explicit figsize later overrides this default.

**Line 6.** n = 120 is the number of one-minute samples. This makes a two-hour synthetic sequence covering 00:00 through 01:59, with no endpoint at 02:00.

**Line 7.** pd.date_range creates 120 evenly spaced pandas timestamps starting at 2026-01-01; freq='min' means one-minute steps. These are simulated event timestamps, not execution time.

**Line 8.** pd.DataFrame builds a table from a dictionary: keys become column names and values become columns. The timestamp array gives row count; the single string sensor-01 is broadcast to all 120 rows.

**Line 9.** np.arange(n) produces integers 0...119. The sine term introduces cyclical variation about 28 °C with amplitude 3; rng.normal(0, .5, n) adds 120 independent zero-mean Gaussian perturbations with standard deviation 0.5 °C. Array addition produces one temperature per timestamp.

**Line 10.** Humidity is a similar synthetic signal around 60%, with cosine variation of amplitude 5 and Gaussian noise of standard deviation 1 percentage point. The two signals are illustrative, not a calibrated sensor relationship.

**Line 12.** Import sqlite3 for relational SQL data storage.

**Line 13.** copy creates an independent DataFrame; rename its device to sensor-02, then add 2 °C to all its temperatures.

**Line 14.** concat stacks two 120-row tables; ignore_index gives the combined 240 rows a fresh integer index.

**Lines 15–16.** Create an in-memory database; convert timestamps to sortable ISO-like strings and export the DataFrame as telemetry without its index.

**Line 17.** Create a composite index on device_id followed by timestamp, intended to assist device-specific time-range queries.

**Line 18.** Report the combined record count.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
filtered=pd.read_sql_query("SELECT * FROM telemetry WHERE device_id=? AND timestamp>=? AND timestamp<?",db,
                           params=("sensor-01","2026-01-01 00:30","2026-01-01 01:00"))
hourly=pd.read_sql_query("SELECT device_id, substr(timestamp,1,13) AS hour, AVG(temperature) AS avg_temp, COUNT(*) AS n FROM telemetry GROUP BY device_id,hour",db)
print("Filtered measurements:",len(filtered))
print(hourly.round(2).to_string(index=False))
```

### Detailed explanation — Code cell 2

**Lines 1–2.** Use parameter placeholders ? and params to select sensor-01 in the half-open interval [00:30,01:00). Parameter binding avoids building SQL from data strings.

**Line 3.** substr(timestamp,1,13) extracts the year-month-day-hour prefix. GROUP BY device_id and hour gives hourly averages and counts.

**Lines 4–5.** Show range count and grouped data rounded for presentation.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
hourly.pivot(index="hour",columns="device_id",values="avg_temp").plot(marker="o")
plt.ylabel("Average temperature (C)"); plt.xticks(rotation=20); plt.tight_layout(); plt.show()
assert len(filtered)==30 and hourly.n.sum()==240
db.close()
```

### Detailed explanation — Code cell 3

**Line 1.** pivot reshapes each hour into a row and each device into a column, enabling side-by-side hourly trend comparison.

**Line 2.** Label the temperature axis, rotate hour tick labels, lay out and show the plot.

**Lines 3–4.** Check the 30-minute selection and 240 records across all hourly groups, then close the database.

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

240 records, a 30-record query and four hourly groups of 60 readings. Sensor-02 averages exactly 2 °C higher than sensor-01 because the second stream is generated that way.

## Extended practice

Change the interval to 00:15–00:45; group data by a 15-minute bucket. Explain what changes when timestamps are timezone-aware.

## Engineering limitations and deployment considerations

This is not a distributed time-series database. An in-memory SQLite index illustrates query design but not multi-node scaling, compression, retention policies or concurrent cloud ingestion.


### Original experiment references

- NumPy — https://numpy.org/doc/stable/
- pandas — https://pandas.pydata.org/docs/
- Matplotlib — https://matplotlib.org/stable/
- Python standard library — https://docs.python.org/3/library/
- SQLite — https://www.sqlite.org/docs.html
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)


---

## Skill Experiment 16: Development of an Interactive Cloud-Based IoT Analytics Dashboard

**Workflow:** Virtual telemetry with injected events → configurable view → summary metrics + four diagnostic charts


### Code cell 1 — Original executable Python

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
rng = np.random.default_rng(42)
plt.rcParams.update({"figure.figsize":(9,3.2),"figure.dpi":95,"axes.grid":True})
n = 120
t = pd.date_range("2026-01-01", periods=n, freq="min")
df = pd.DataFrame({"timestamp": t, "device_id": "sensor-01",
                   "temperature": 28 + 3*np.sin(np.arange(n)/12) + rng.normal(0,.5,n),
                   "humidity": 60 + 5*np.cos(np.arange(n)/14) + rng.normal(0,1,n)})

df.loc[[30,50,91],"temperature"]=[36,38,37]
print(df.tail().round(2))
```

### Detailed explanation — Code cell 1

**Line 1.** numpy is imported as np. NumPy supplies arrays, vector operations and pseudo-random generation; np is an alias, not a different library.

**Line 2.** pandas is imported as pd. A DataFrame is a table of named columns, while a Series is one indexed column. pandas helps construct, select, summarize and export sensor data.

**Line 3.** matplotlib.pyplot is imported as plt. pyplot creates figures, axes, line charts and other diagnostic plots inside the notebook.

**Line 4.** default_rng(42) creates an independent NumPy pseudo-random generator. The seed 42 makes generated values repeatable when the code and library behavior are unchanged. It does not make them physically measured values.

**Line 5.** rcParams.update changes notebook plot defaults: figure size 9 × 3.2 inches, resolution 95 dots per inch and grid lines enabled. Explicit figsize later overrides this default.

**Line 6.** n = 120 is the number of one-minute samples. This makes a two-hour synthetic sequence covering 00:00 through 01:59, with no endpoint at 02:00.

**Line 7.** pd.date_range creates 120 evenly spaced pandas timestamps starting at 2026-01-01; freq='min' means one-minute steps. These are simulated event timestamps, not execution time.

**Line 8.** pd.DataFrame builds a table from a dictionary: keys become column names and values become columns. The timestamp array gives row count; the single string sensor-01 is broadcast to all 120 rows.

**Line 9.** np.arange(n) produces integers 0...119. The sine term introduces cyclical variation about 28 °C with amplitude 3; rng.normal(0, .5, n) adds 120 independent zero-mean Gaussian perturbations with standard deviation 0.5 °C. Array addition produces one temperature per timestamp.

**Line 10.** Humidity is a similar synthetic signal around 60%, with cosine variation of amplitude 5 and Gaussian noise of standard deviation 1 percentage point. The two signals are illustrative, not a calibrated sensor relationship.

**Line 12.** loc selects rows 30, 50, 91 by index label and replaces their temperatures with 36, 38 and 37 °C, intentionally exceeding the default threshold.

**Line 13.** Print the last five readings rounded to two decimal places.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
def dashboard(data,limit=35,last_n=120):
    view=data.tail(last_n).copy()
    alerts=view.temperature>limit
    print(f"Latest: {view.temperature.iloc[-1]:.1f} C | Average: {view.temperature.mean():.1f} C | Alerts: {alerts.sum()}")
    fig, ax=plt.subplots(2,2,figsize=(10,6))
    ax[0,0].plot(view.timestamp,view.temperature); ax[0,0].axhline(limit,color="red",linestyle="--"); ax[0,0].set_title("Temperature (C)")
    ax[0,1].plot(view.timestamp,view.humidity,color="teal"); ax[0,1].set_title("Humidity (%)")
    ax[1,0].bar(["Normal","Alert"],[(~alerts).sum(),alerts.sum()],color=["seagreen","crimson"]); ax[1,0].set_title("Alert count")
    ax[1,1].hist(view.temperature,bins=14,color="slateblue"); ax[1,1].set_title("Temperature distribution")
    for a in ax[0]: a.tick_params(axis="x",rotation=30)
    plt.tight_layout(); plt.show()
    return int(alerts.sum())
```

### Detailed explanation — Code cell 2

**Line 1.** Define a reusable function with input data, alarm limit default 35 and recent-sample count default 120.

**Line 2.** tail selects the last last_n rows; copy prevents changes to the original DataFrame.

**Lines 3–4.** Compare each temperature with the threshold, forming a Boolean Series. iloc[-1] reads the latest temperature, mean computes average and sum counts True values; f-string formats the display.

**Line 5.** Create a 2×2 grid of axes and size the figure to 10×6 inches.

**Lines 6–7.** Plot temperature and its horizontal alarm threshold, then humidity against timestamps in the adjacent panel.

**Line 8.** ~alerts inverts the Boolean mask to count normal readings; bar heights compare normal and alert counts.

**Line 9.** hist groups temperatures into 14 bins to show their empirical distribution.

**Lines 10–11.** Rotate top-row time labels, adjust spacing, and display.

**Line 12.** Return the number of alerts as a standard Python int.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
a=dashboard(df,limit=35,last_n=120)
b=dashboard(df,limit=30,last_n=60)
assert a>=3
```

### Detailed explanation — Code cell 3

**Line 1.** Render all 120 samples at a 35 °C limit; store the returned count as a.

**Line 2.** Render only the latest 60 samples using the stricter 30 °C limit; store count as b.

**Line 3.** Check the first dashboard detected at least the three injected alarms.

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

The stored first dashboard reports 3 alerts; the second reports 19. Different thresholds and view windows change both the event count and the histogram.

## Extended practice

Try both limits with the same sample window to isolate the effect of the alarm threshold.

## Engineering limitations and deployment considerations

Interaction means changing parameters and rerunning a function; this is not a continuously updating deployed web dashboard. Empty views would cause iloc[-1] to fail.


### Original experiment references

- NumPy — https://numpy.org/doc/stable/
- pandas — https://pandas.pydata.org/docs/
- Matplotlib — https://matplotlib.org/stable/
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)


---

## Skill Experiment 17: Simulation of Apache Kafka-Based Distributed IoT Event Streaming

**Workflow:** Producer → stable partition assignment → append-only log offsets → incremental consumer poll


### Code cell 1 — Original executable Python

```python
from collections import defaultdict
topic=[[],[]]
def produce(device,value):
    partition=device%len(topic)
    event={"device":device,"temperature":value,"offset":len(topic[partition])}
    topic[partition].append(event)
for d,v in [(0,27),(1,29),(2,31),(1,35),(0,32),(3,30)]: produce(d,v)
print("Partition logs:",topic)
```

### Detailed explanation — Code cell 1

**Line 1.** Import defaultdict, although the current implementation does not use it. It can be removed without changing behavior.

**Line 2.** Two empty lists model partitions in one topic.

**Lines 3–4.** produce accepts device and temperature. Modulo partitions integer device IDs deterministically: even IDs go to 0; odd IDs to 1.

**Line 5.** Each partition's current length is used as the next zero-based offset; the dictionary stores device, temperature and offset.

**Line 6.** Append the record to its partition log, preserving order within that partition.

**Lines 7–8.** Produce six sample events then display both partition logs.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
offsets={0:0,1:0}
def poll():
    events=[]
    for p,log in enumerate(topic):
        events.extend(log[offsets[p]:])
        offsets[p]=len(log)
    return events
first=poll()
print("First poll:",first)
print("Next poll:",poll())
```

### Detailed explanation — Code cell 2

**Line 1.** The offsets dictionary tracks the next unread offset for each partition; both start at 0.

**Lines 2–3.** Create poll and initialize its result list.

**Lines 4–6.** enumerate pairs partition number with log; slicing from offsets[p] retrieves only unseen items. extend appends those items; the offset advances to the log length.

**Lines 7–10.** Return the batch, read the first six records, then poll again; no new records means an empty list.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
produce(1,40)
next_batch=poll()
print("Incremental read:",next_batch)
print("Consumer offsets:",offsets)
assert len(first)==6 and len(next_batch)==1
assert all([e["offset"] for e in p]==list(range(len(p))) for p in topic)
```

### Detailed explanation — Code cell 3

**Lines 1–4.** Publish one additional event from device 1, poll again and show the new event and updated next-offset positions.

**Lines 5–6.** Verify six initial and one incremental record; confirm every partition's offset sequence equals range(len(p)). all requires all partitions to pass.

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

The final event is in partition 1 at offset 3. The consumer advances to offsets {0: 3, 1: 4}. The result illustrates ordering per partition, not global chronology.

## Extended practice

Try three partitions and a second consumer's independent offset dictionary. Show that both can read the same log.

## Engineering limitations and deployment considerations

No real Kafka brokers, replication, durable offsets, rebalance or consumer groups are deployed. A partition index is not a topic-wide unique offset.


### Original experiment references

- Python standard library — https://docs.python.org/3/library/
- Apache Kafka official introduction — https://kafka.apache.org/intro/
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)


---

## Skill Experiment 18: Emulation of Apache Flink-Based Stateful Stream Processing

**Workflow:** Out-of-order events → sorted event-time index → fixed and rolling time windows → visual comparison


### Code cell 1 — Original executable Python

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
rng = np.random.default_rng(42)
plt.rcParams.update({"figure.figsize":(9,3.2),"figure.dpi":95,"axes.grid":True})
n = 120
t = pd.date_range("2026-01-01", periods=n, freq="min")
df = pd.DataFrame({"timestamp": t, "device_id": "sensor-01",
                   "temperature": 28 + 3*np.sin(np.arange(n)/12) + rng.normal(0,.5,n),
                   "humidity": 60 + 5*np.cos(np.arange(n)/14) + rng.normal(0,1,n)})

shuffled=df.sample(frac=1,random_state=42)
print(shuffled[["timestamp","temperature"]].head().round(2).to_string(index=False))
```

### Detailed explanation — Code cell 1

**Line 1.** numpy is imported as np. NumPy supplies arrays, vector operations and pseudo-random generation; np is an alias, not a different library.

**Line 2.** pandas is imported as pd. A DataFrame is a table of named columns, while a Series is one indexed column. pandas helps construct, select, summarize and export sensor data.

**Line 3.** matplotlib.pyplot is imported as plt. pyplot creates figures, axes, line charts and other diagnostic plots inside the notebook.

**Line 4.** default_rng(42) creates an independent NumPy pseudo-random generator. The seed 42 makes generated values repeatable when the code and library behavior are unchanged. It does not make them physically measured values.

**Line 5.** rcParams.update changes notebook plot defaults: figure size 9 × 3.2 inches, resolution 95 dots per inch and grid lines enabled. Explicit figsize later overrides this default.

**Line 6.** n = 120 is the number of one-minute samples. This makes a two-hour synthetic sequence covering 00:00 through 01:59, with no endpoint at 02:00.

**Line 7.** pd.date_range creates 120 evenly spaced pandas timestamps starting at 2026-01-01; freq='min' means one-minute steps. These are simulated event timestamps, not execution time.

**Line 8.** pd.DataFrame builds a table from a dictionary: keys become column names and values become columns. The timestamp array gives row count; the single string sensor-01 is broadcast to all 120 rows.

**Line 9.** np.arange(n) produces integers 0...119. The sine term introduces cyclical variation about 28 °C with amplitude 3; rng.normal(0, .5, n) adds 120 independent zero-mean Gaussian perturbations with standard deviation 0.5 °C. Array addition produces one temperature per timestamp.

**Line 10.** Humidity is a similar synthetic signal around 60%, with cosine variation of amplitude 5 and Gaussian noise of standard deviation 1 percentage point. The two signals are illustrative, not a calibrated sensor relationship.

**Line 12.** sample(frac=1) shuffles all rows without removing any; random_state makes the shuffle reproducible.

**Line 13.** Print timestamp and temperature from the shuffled data to illustrate arrival order differing from event time.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
ordered=shuffled.sort_values("timestamp").set_index("timestamp")
tumbling=ordered.temperature.resample("10min").agg(["mean","count"])
sliding=ordered.temperature.rolling("10min",min_periods=1).mean()
print("Tumbling:\n",tumbling.head().round(2))
print("Sliding:\n",sliding.head().round(2))
```

### Detailed explanation — Code cell 2

**Line 1.** Sort by event timestamp and set timestamp as a DatetimeIndex so time-window methods can operate on actual times.

**Line 2.** resample('10min') groups readings into adjacent non-overlapping ten-minute bins. agg computes both mean and count per bin.

**Line 3.** rolling('10min', min_periods=1) calculates a trailing time-window average at each sample, even for an initially incomplete window.

**Lines 4–5.** Print the first few values of each windowing strategy.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
plt.plot(ordered.temperature,label="Raw",alpha=.35)
plt.step(tumbling.index,tumbling["mean"],where="post",label="Tumbling")
plt.plot(sliding,label="Sliding")
plt.legend(); plt.xticks(rotation=20); plt.tight_layout(); plt.show()
assert tumbling["count"].sum()==len(df)
```

### Detailed explanation — Code cell 3

**Line 1.** Plot raw temperatures against their timestamp index with weaker opacity for readability.

**Line 2.** A step plot with where='post' displays each fixed-window mean from its start until the next window start.

**Lines 3–4.** Overlay the rolling mean, add a legend, rotate time labels, and display.

**Line 5.** The sum of tumbling counts must equal 120, demonstrating all readings belong to a fixed bin.

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

120 samples make 12 fixed windows of 10 readings each. The first bin mean is approximately 28.90 °C. The rolling average changes at every observation and smooths noise.

## Extended practice

Change the bin width to 15 minutes; compare row-count and time-based rolling windows after dropping some samples.

## Engineering limitations and deployment considerations

Sorting complete data first is batch processing; this is a pandas emulation of Flink-style windows, not a real streaming runtime with watermarks, checkpoints or late-event handling.


### Original experiment references

- NumPy — https://numpy.org/doc/stable/
- pandas — https://pandas.pydata.org/docs/
- Matplotlib — https://matplotlib.org/stable/
- Apache Flink timing concepts — https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/time/
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)


---

## Skill Experiment 19: Real-Time Complex Event Processing for IoT Alert Generation

**Workflow:** Sensor events → conjunction rule → stateful consecutive counter → alert on pattern completion


### Code cell 1 — Original executable Python

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
rng = np.random.default_rng(42)
plt.rcParams.update({"figure.figsize":(9,3.2),"figure.dpi":95,"axes.grid":True})
n = 120
t = pd.date_range("2026-01-01", periods=n, freq="min")
df = pd.DataFrame({"timestamp": t, "device_id": "sensor-01",
                   "temperature": 28 + 3*np.sin(np.arange(n)/12) + rng.normal(0,.5,n),
                   "humidity": 60 + 5*np.cos(np.arange(n)/14) + rng.normal(0,1,n)})

df.loc[40:42,"temperature"]=39
df.loc[40:42,"humidity"]=25
```

### Detailed explanation — Code cell 1

**Line 1.** numpy is imported as np. NumPy supplies arrays, vector operations and pseudo-random generation; np is an alias, not a different library.

**Line 2.** pandas is imported as pd. A DataFrame is a table of named columns, while a Series is one indexed column. pandas helps construct, select, summarize and export sensor data.

**Line 3.** matplotlib.pyplot is imported as plt. pyplot creates figures, axes, line charts and other diagnostic plots inside the notebook.

**Line 4.** default_rng(42) creates an independent NumPy pseudo-random generator. The seed 42 makes generated values repeatable when the code and library behavior are unchanged. It does not make them physically measured values.

**Line 5.** rcParams.update changes notebook plot defaults: figure size 9 × 3.2 inches, resolution 95 dots per inch and grid lines enabled. Explicit figsize later overrides this default.

**Line 6.** n = 120 is the number of one-minute samples. This makes a two-hour synthetic sequence covering 00:00 through 01:59, with no endpoint at 02:00.

**Line 7.** pd.date_range creates 120 evenly spaced pandas timestamps starting at 2026-01-01; freq='min' means one-minute steps. These are simulated event timestamps, not execution time.

**Line 8.** pd.DataFrame builds a table from a dictionary: keys become column names and values become columns. The timestamp array gives row count; the single string sensor-01 is broadcast to all 120 rows.

**Line 9.** np.arange(n) produces integers 0...119. The sine term introduces cyclical variation about 28 °C with amplitude 3; rng.normal(0, .5, n) adds 120 independent zero-mean Gaussian perturbations with standard deviation 0.5 °C. Array addition produces one temperature per timestamp.

**Line 10.** Humidity is a similar synthetic signal around 60%, with cosine variation of amplitude 5 and Gaussian noise of standard deviation 1 percentage point. The two signals are illustrative, not a calibrated sensor relationship.

**Lines 12–13.** loc[40:42] includes labels 40, 41 and 42. Set all three temperatures to 39 °C and humidity to 25%, creating a heat-and-dry episode.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
consecutive=0; alerts=[]
for r in df.itertuples():
    if r.temperature>35 and r.humidity<35:
        consecutive+=1
        if consecutive==3: alerts.append({"timestamp":r.timestamp,"device":r.device_id,"reason":"Heat and dry for 3 consecutive samples"})
    else: consecutive=0
print(pd.DataFrame(alerts).to_string(index=False))
```

### Detailed explanation — Code cell 2

**Line 1.** Initialize consecutive-match state to zero and an empty alert list.

**Lines 2–3.** Iterate row by row as named tuples. The event matches only when temperature is above 35 and humidity below 35.

**Lines 4–5.** Increment the match count; append an alert only when the count reaches exactly three, including time, device, and explanation.

**Line 6.** Reset to zero whenever the pattern fails, so nonconsecutive matches cannot accumulate.

**Line 7.** Convert the alert dictionaries to a DataFrame for readable display.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
fig,ax=plt.subplots(2,1,figsize=(9,5))
ax[0].plot(df.timestamp,df.temperature); ax[0].axhline(35,color="red"); ax[0].set_ylabel("Temperature (C)")
ax[1].plot(df.timestamp,df.humidity); ax[1].axhline(35,color="red"); ax[1].set_ylabel("Humidity (%)")
for a in ax:
    for alert in alerts: a.axvline(alert["timestamp"],color="black",linestyle="--")
plt.tight_layout(); plt.show()
assert len(alerts)==1
```

### Detailed explanation — Code cell 3

**Line 1.** Create two aligned diagnostic panels.

**Lines 2–3.** Chart temperature and humidity, each with its threshold line and physical unit.

**Lines 4–5.** For each axis and alert, draw a vertical dashed line at the detection timestamp, highlighting where the pattern completes.

**Lines 6–7.** Display the plots and assert exactly one alert was detected.

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

The generated episode occurs at rows 40–42; the alert is issued at 00:42, on the third matching sample. Continuing a matching run beyond three does not emit duplicates.

## Extended practice

Create a second qualifying run after a break, and verify two alerts. Test a run of only two samples.

## Engineering limitations and deployment considerations

The counter operates on consecutive rows, not an explicit time duration, and assumes one ordered device stream. Missing or out-of-order events and multiple devices require per-device state and time checks.


### Original experiment references

- NumPy — https://numpy.org/doc/stable/
- pandas — https://pandas.pydata.org/docs/
- Matplotlib — https://matplotlib.org/stable/
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)


---

## Skill Experiment 20: Intelligent Anomaly Detection in Continuous Industrial IoT Streams

**Workflow:** Normal training telemetry + separate injected faults → Isolation Forest → per-event decision → confusion matrix


### Code cell 1 — Original executable Python

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
rng = np.random.default_rng(42)
plt.rcParams.update({"figure.figsize":(9,3.2),"figure.dpi":95,"axes.grid":True})

from sklearn.ensemble import IsolationForest
from sklearn.metrics import confusion_matrix,classification_report
train=pd.DataFrame({"temperature":rng.normal(45,2,240),"vibration":rng.normal(2,.2,240)})
test=pd.DataFrame({"temperature":rng.normal(45,2,80),"vibration":rng.normal(2,.2,80)})
fault_idx=[10,24,40,55,71]
test.loc[fault_idx,"temperature"]+=15
test.loc[fault_idx,"vibration"]+=3
truth=np.zeros(len(test),dtype=int); truth[fault_idx]=1
```

### Detailed explanation — Code cell 1

**Line 1.** numpy is imported as np. NumPy supplies arrays, vector operations and pseudo-random generation; np is an alias, not a different library.

**Line 2.** pandas is imported as pd. A DataFrame is a table of named columns, while a Series is one indexed column. pandas helps construct, select, summarize and export sensor data.

**Line 3.** matplotlib.pyplot is imported as plt. pyplot creates figures, axes, line charts and other diagnostic plots inside the notebook.

**Line 4.** default_rng(42) creates an independent NumPy pseudo-random generator. The seed 42 makes generated values repeatable when the code and library behavior are unchanged. It does not make them physically measured values.

**Line 5.** rcParams.update changes notebook plot defaults: figure size 9 × 3.2 inches, resolution 95 dots per inch and grid lines enabled. Explicit figsize later overrides this default.

**Lines 7–8.** Import IsolationForest for unsupervised anomaly detection and classification evaluation utilities.

**Lines 9–10.** Generate 240 normal training records and 80 independent normal test records, with temperature around 45 and vibration around 2.

**Lines 11–13.** Identify five test rows and shift each temperature by 15 and vibration by 3 to simulate faults. Because only test rows are altered, the fit does not see these labels.

**Line 14.** Construct a ground-truth integer array initialized to zero and set the five fault indices to one. These labels are for evaluation, not model fitting.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
model=IsolationForest(n_estimators=80,contamination=.04,random_state=42).fit(train)
pred=np.array([int(model.predict(test.iloc[[i]])[0]==-1) for i in range(len(test))])
print(confusion_matrix(truth,pred,labels=[0,1]))
print(classification_report(truth,pred,zero_division=0))
```

### Detailed explanation — Code cell 2

**Line 1.** Fit an ensemble of 80 isolation trees. Random splits tend to isolate unusual observations in fewer splits. contamination=.04 sets the estimated threshold using training scores; random_state controls repeatability.

**Line 2.** For every test row, iloc[[i]] retains a two-dimensional DataFrame. predict returns −1 for anomaly and +1 otherwise; compare to −1 and cast to int for binary 1/0 labels.

**Lines 3–4.** The matrix uses labels [0,1], actual classes as rows and predicted classes as columns. classification_report prints precision, recall, F1 and support; zero_division=0 assigns zero to undefined metrics.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
plt.scatter(train.temperature,train.vibration,label="Training normal",alpha=.25)
plt.scatter(test.temperature,test.vibration,c=pred,cmap="coolwarm",edgecolors="black",linewidths=.3,label="Test")
plt.scatter(test.loc[fault_idx,"temperature"],test.loc[fault_idx,"vibration"],facecolors="none",edgecolors="black",s=130,label="Injected fault")
plt.legend(); plt.xlabel("Temperature (C)"); plt.ylabel("Vibration (arbitrary units)"); plt.show()
```

### Detailed explanation — Code cell 3

**Line 1.** Draw normal training readings as a translucent scatter cloud.

**Line 2.** Plot test readings with color determined by predicted label.

**Line 3.** Mark known injected faults as larger hollow circles, distinguishing truth from prediction.

**Line 4.** Set labels, legend and display the scatter plot.

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

Stored matrix [[71,4],[0,5]]: 71 true negatives, 4 false alarms, no missed faults and 5 true positives. Accuracy=76/80=95%; fault precision=5/9≈55.6%; recall=5/5=100%; F1≈0.714. The high recall does not eliminate false positives.

## Extended practice

Vary contamination and fault magnitude. Compare precision and recall on the same held-out data.

## Engineering limitations and deployment considerations

Artificial faults are strongly separated in this simulation. Contamination is a threshold parameter, not evidence of a known real fault rate, and performance on synthetic data does not establish field reliability.


### Original experiment references

- NumPy — https://numpy.org/doc/stable/
- pandas — https://pandas.pydata.org/docs/
- Matplotlib — https://matplotlib.org/stable/
- scikit-learn — https://scikit-learn.org/stable/
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)


---

## Skill Experiment 21: Parallel IoT Stream Processing and Performance Benchmarking

**Workflow:** Synthetic I/O workload → sequential reference → four-worker thread pool → throughput and speedup


### Code cell 1 — Original executable Python

```python
import time
from concurrent.futures import ThreadPoolExecutor
import pandas as pd
import matplotlib.pyplot as plt
events=[{"id":i,"temperature":25+i%10} for i in range(60)]
def process(event):
    time.sleep(.01)
    return event["id"],round(event["temperature"]*9/5+32,2)
```

### Detailed explanation — Code cell 1

**Lines 1–4.** time provides timing and sleep; ThreadPoolExecutor runs functions concurrently using threads; pandas and matplotlib report performance.

**Line 5.** Create 60 events with IDs 0–59 and cycling temperatures 25–34 °C using modulo 10.

**Lines 6–8.** process simulates a 10 ms I/O wait, converts Celsius to Fahrenheit, rounds to two decimals, and returns an ID-value tuple.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
start=time.perf_counter()
seq=list(map(process,events))
t_seq=time.perf_counter()-start
start=time.perf_counter()
with ThreadPoolExecutor(max_workers=4) as pool:
    parallel=list(pool.map(process,events))
t_par=time.perf_counter()-start
assert seq==parallel
report=pd.DataFrame({"mode":["Sequential","4 threads"],"seconds":[t_seq,t_par],"messages_per_second":[len(events)/t_seq,len(events)/t_par]})
print(report.round(3).to_string(index=False))
print("Observed speedup:",round(t_seq/t_par,2))
```

### Detailed explanation — Code cell 2

**Lines 1–3.** perf_counter is a high-resolution elapsed-time clock. map processes records sequentially; list consumes every result so the timer includes all processing.

**Lines 4–7.** Reset start time and construct a thread pool with four workers. pool.map schedules tasks and yields results in input order; context exit waits for workers to finish.

**Line 8.** Assert complete equivalence of outputs: timing is meaningful only when both methods perform the same task.

**Lines 9–11.** Build a performance table; throughput = messages/seconds, speedup = sequential seconds/parallel seconds. Print rounded metrics.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
report.plot.bar(x="mode",y="messages_per_second",legend=False,rot=0,color=["#64748b","#0d9488"])
plt.ylabel("Messages / second"); plt.tight_layout(); plt.show()
```

### Detailed explanation — Code cell 3

**Lines 1–2.** Draw throughput bars for both modes and label the measurement unit.

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

The stored run spent about 0.609 s sequentially versus 0.176 s in the thread pool, with roughly 3.47× speedup. Timings vary by environment and scheduling.

## Extended practice

Compare 1, 2, 4 and 8 workers with the same events. Replace the simulated wait with CPU arithmetic and compare again.

## Engineering limitations and deployment considerations

Sleep imitates I/O latency; this is not a distributed benchmark. Threads do not guarantee CPU-bound speedups; runtime overhead and actual hardware/network behavior differ.


### Original experiment references

- Python standard library — https://docs.python.org/3/library/
- pandas — https://pandas.pydata.org/docs/
- Matplotlib — https://matplotlib.org/stable/
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)


---

## Skill Experiment 22: Implementation of TLS-Based Secure IoT Telemetry Communication

**Workflow:** Generate ephemeral server identity → verified TLS handshake over local socket pair → send telemetry → acknowledge


### Code cell 1 — Original executable Python

```python
import ssl, socket, threading, tempfile, pathlib, datetime
from cryptography import x509
from cryptography.x509.oid import NameOID
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import rsa
key=rsa.generate_private_key(public_exponent=65537,key_size=2048)
name=x509.Name([x509.NameAttribute(NameOID.COMMON_NAME,"localhost")])
now=datetime.datetime.now(datetime.timezone.utc)
cert=(x509.CertificateBuilder().subject_name(name).issuer_name(name).public_key(key.public_key())
      .serial_number(x509.random_serial_number()).not_valid_before(now-datetime.timedelta(days=1))
      .not_valid_after(now+datetime.timedelta(days=1))
      .add_extension(x509.SubjectAlternativeName([x509.DNSName("localhost")]),critical=False)
      .sign(key,hashes.SHA256()))
print("Generated certificate for:",cert.subject.rfc4514_string())
```

### Detailed explanation — Code cell 1

**Line 1.** ssl handles TLS; socket provides connected endpoints; threading lets server and client perform handshakes concurrently; tempfile/pathlib manage files; datetime creates certificate validity timestamps.

**Lines 2–5.** cryptography supplies X.509 certificate building, name identifiers, serialization, digest algorithms and RSA key generation.

**Line 6.** Generate a fresh 2048-bit RSA private key with public exponent 65537; private key stays inside the runtime.

**Lines 7–8.** Create an X.509 common name localhost and a timezone-aware UTC timestamp.

**Lines 9–13.** Build a self-signed certificate: issuer equals subject, public key corresponds to the private key, serial is random, validity spans one day before and after generation, SAN names localhost, and the final certificate is signed with SHA-256.

**Line 14.** Print the certificate subject, not the private key.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
payload=b'{"device":"T1","temperature":29.5}'
with tempfile.TemporaryDirectory() as tmp:
    cert_path=pathlib.Path(tmp)/"cert.pem"; key_path=pathlib.Path(tmp)/"key.pem"
    cert_path.write_bytes(cert.public_bytes(serialization.Encoding.PEM))
    key_path.write_bytes(key.private_bytes(serialization.Encoding.PEM,serialization.PrivateFormat.PKCS8,serialization.NoEncryption()))
    server_ctx=ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
    server_ctx.minimum_version=ssl.TLSVersion.TLSv1_2
    server_ctx.load_cert_chain(str(cert_path),str(key_path))
    client_ctx=ssl.create_default_context(cafile=str(cert_path))
    client_ctx.minimum_version=ssl.TLSVersion.TLSv1_2
    a,b=socket.socketpair()
    a.settimeout(5); b.settimeout(5)
    received=[]; errors=[]
    def server():
        try:
            with server_ctx.wrap_socket(a,server_side=True) as conn:
                received.append(conn.recv(4096)); conn.sendall(b"ACK")
        except Exception as exc: errors.append(str(exc))
    worker=threading.Thread(target=server); worker.start()
    with client_ctx.wrap_socket(b,server_hostname="localhost") as conn:
        print("Negotiated:",conn.version(),"Cipher:",conn.cipher()[0])
        conn.sendall(payload); ack=conn.recv(1024)
    worker.join(6)
print("Server received:",received,"Client acknowledgement:",ack)
```

### Detailed explanation — Code cell 2

**Lines 1–3.** The telemetry payload is bytes. TemporaryDirectory provides automatically cleaned local storage; pathlib creates PEM paths.

**Lines 4–5.** Write the public certificate and PKCS#8 private key to temporary PEM files. NoEncryption is acceptable here only for ephemeral controlled lab use; never publish the key.

**Lines 6–8.** Create a TLS-server SSLContext, require at least TLS 1.2, and load its matching certificate and key.

**Lines 9–10.** Create a client context explicitly trusting this self-signed certificate and requiring at least TLS 1.2. The default context checks certificates and hostnames.

**Lines 11–13.** socketpair creates two connected local endpoints, each with a timeout to avoid indefinite waits; maintain received bytes and error records.

**Lines 14–18.** Define a server function that negotiates TLS in server mode, reads the payload, sends ACK, and records exceptions. with closes the wrapped socket.

**Lines 19–20.** Start the server in a separate thread, then wrap the client endpoint using server_hostname='localhost' so hostname verification matches the certificate's SAN.

**Lines 21–22.** Display negotiated protocol and cipher; send the complete payload using sendall and receive the reply.

**Lines 23–24.** Join the worker with a six-second timeout; print received message and acknowledgement after leaving the temporary-directory context.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
assert not errors and received==[payload] and ack==b"ACK"
print("Verified: encrypted TLS transport completed with hostname and certificate verification enabled.")
```

### Detailed explanation — Code cell 3

**Line 1.** Assert absence of server-side errors, exact payload equality and exact ACK.

**Line 2.** Report that the real encrypted TLS exchange and server verification succeeded.

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

The saved run negotiated TLS 1.3 and TLS_AES_256_GCM_SHA384, received the intended bytes and acknowledged them. The exact protocol and cipher depend on environment. TLS is actually executed locally, not mocked.

## Extended practice

Change the hostname to a nonmatching name in a separate copy to observe certificate verification failure; restore the correct hostname afterward.

## Engineering limitations and deployment considerations

This verifies the server, not mutual TLS device identity. Temporary unencrypted key storage and a self-signed trust anchor are lab choices. A production system needs certificate lifecycle management, secure key custody, robust message framing, and appropriate identity controls.


### Original experiment references

- Python standard library — https://docs.python.org/3/library/
- cryptography — https://cryptography.io/en/latest/
- Python ssl docs — https://docs.python.org/3/library/ssl.html
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)


---

## Skill Experiment 23: Cryptographic Integrity Verification of IoT Data Transactions

**Workflow:** Canonical JSON → keyed cryptographic MAC → compare received tag → detect tampering


### Code cell 1 — Original executable Python

```python
import hmac,hashlib,secrets,json
key=secrets.token_bytes(32)
message={"device":"T1","temperature":29.5,"sequence":1}
def canonical(m):
    return json.dumps(m,sort_keys=True,separators=(",",":")).encode()
def sign(m): return hmac.new(key,canonical(m),hashlib.sha256).hexdigest()
tag=sign(message)
print("Original message:",message)
print("HMAC tag:",tag)
```

### Detailed explanation — Code cell 1

**Line 1.** hmac and hashlib provide keyed message authentication and SHA-256; secrets generates cryptographically secure random bytes; json serializes telemetry.

**Line 2.** Generate a 32-byte secret for this session. Keep it private; do not share it in notebook outputs or GitHub.

**Line 3.** Create a sample message including device, temperature and sequence number.

**Lines 4–5.** canonical serializes JSON with sorted keys and no extra spaces, then encodes it to bytes. Both parties must agree on the exact byte representation.

**Lines 6–7.** sign computes HMAC-SHA256 over canonical bytes using the secret and returns a 64-character hex representation of the 32-byte MAC; tag holds the original MAC.

**Lines 8–9.** Print the message and tag, not the secret.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
def verify(m,provided): return hmac.compare_digest(sign(m),provided)
modified=dict(message,temperature=99.0)
print("Original accepted:",verify(message,tag))
print("Modified accepted:",verify(modified,tag))
```

### Detailed explanation — Code cell 2

**Line 1.** verify recomputes the tag and uses compare_digest, designed to reduce timing differences during equality checks.

**Line 2.** Create a modified dictionary with the same fields except temperature=99, leaving the original unchanged.

**Lines 3–4.** Test the original message with its tag, then the modified message against that same tag.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
assert verify(message,tag) and not verify(modified,tag)
print("An unchanged replay still verifies without sequence-state checks:",verify(message,tag))
```

### Detailed explanation — Code cell 3

**Line 1.** Assert the authentic message validates and modified message fails.

**Line 2.** Show that submitting an unchanged message a second time still succeeds because verify keeps no sequence-number state.

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

Original accepted: True; modified accepted: False. HMAC protects integrity and demonstrates possession of a shared secret, not confidentiality. A replay remains valid.

## Extended practice

Change only the sequence value without recomputing the tag; then design a stored last-sequence check for each device.

## Engineering limitations and deployment considerations

An HMAC is not encryption or a public-key signature. Secure key provisioning, canonicalization agreement and replay protection are needed in practice.


### Original experiment references

- Python standard library — https://docs.python.org/3/library/
- Python hmac docs — https://docs.python.org/3/library/hmac.html
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)


---

## Skill Experiment 24: Identity-Based Authentication and Role-Based Authorization of IoT Devices

**Workflow:** Device token registry → authenticate identity → check role permissions → audit outcomes


### Code cell 1 — Original executable Python

```python
import secrets,hmac,pandas as pd
registry={"T1":{"role":"sensor","token":secrets.token_urlsafe(24)},
          "admin1":{"role":"admin","token":secrets.token_urlsafe(24)}}
permissions={"sensor":{"publish"},"admin":{"publish","read","configure"}}
print("Registered devices:",[(k,v["role"]) for k,v in registry.items()])
```

### Detailed explanation — Code cell 1

**Line 1.** secrets generates random tokens; hmac supports constant-time-style comparisons; pandas formats results.

**Lines 2–3.** Create registry entries T1 and admin1 with sensor and admin roles and independent URL-safe random tokens based on 24 random bytes.

**Line 4.** Permissions maps each role to a set of permitted actions: sensor may publish, admin may publish/read/configure.

**Line 5.** Print only registered identities and roles; the credentials are not included.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
def authorize(identity,token,action):
    record=registry.get(identity)
    if record is None or not hmac.compare_digest(record["token"],token):
        return "DENIED: authentication"
    if action not in permissions[record["role"]]:
        return "DENIED: authorization"
    return "ALLOWED"
tests=[("T1",registry["T1"]["token"],"publish"),("T1",registry["T1"]["token"],"configure"),
       ("admin1",registry["admin1"]["token"],"configure"),("T1","wrong","publish"),("unknown","wrong","read")]
```

### Detailed explanation — Code cell 2

**Lines 1–2.** authorize accepts claimed identity, presented token and requested action; look up the identity in the registry.

**Lines 3–4.** Short-circuit evaluation rejects unknown identities or tokens that fail compare_digest. This is authentication: who are you?

**Lines 5–7.** If authenticated, check membership of the requested action in that role's set. This is authorization: what are you allowed to do? Return an explicit decision.

**Lines 8–9.** Construct five cases: legitimate publish, forbidden sensor configuration, legitimate admin configuration, wrong token and unknown identity.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
report=pd.DataFrame([{"identity":i,"action":a,"decision":authorize(i,t,a)} for i,t,a in tests])
print(report.to_string(index=False))
assert report.decision.tolist()==["ALLOWED","DENIED: authorization","ALLOWED","DENIED: authentication","DENIED: authentication"]
```

### Detailed explanation — Code cell 3

**Lines 1–2.** The list comprehension unpacks each test and records identity, action and decision in a DataFrame, without storing the presented token.

**Line 3.** Assert the precise five expected outcomes, verifying both allowed and disallowed paths.

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

T1 publish and admin1 configure are allowed. T1 configure is denied authorization; wrong credentials and unknown devices are denied authentication.

## Extended practice

Add an analyst role with read-only access and test every available action. Add disabled status and reject it before authorization.

## Engineering limitations and deployment considerations

Runtime tokens are illustrative bearer credentials, not a production identity provider. Use secure credential storage, transport security, expiration, rotation, rate limits and audit controls.


### Original experiment references

- Python standard library — https://docs.python.org/3/library/
- pandas — https://pandas.pydata.org/docs/
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)


---

## Skill Experiment 25: Design of a Fault-Tolerant Multi-Service IoT Analytics Architecture

**Workflow:** Event ingestion → bounded retries → unique-key deduplication → success log or dead-letter list


### Code cell 1 — Original executable Python

```python
import sqlite3,pandas as pd
events=[{"id":i,"temperature":25+i} for i in range(10)]
events.append(dict(events[2]))
events.append({"id":10,"temperature":27})
attempts={}; dead=[]; log=[]
db=sqlite3.connect(":memory:")
db.execute("CREATE TABLE telemetry (id INTEGER PRIMARY KEY, temperature REAL NOT NULL)")
```

### Detailed explanation — Code cell 1

**Line 1.** sqlite3 provides database transactions and constraints; pandas provides reporting.

**Lines 2–4.** Generate 10 unique IDs 0–9, append a duplicate ID 2, and append one additional ID 10 designated to fail permanently.

**Line 5.** Initialize per-ID attempt counts, permanently failed event storage and attempt logs.

**Lines 6–7.** Open an in-memory SQL database. id is an INTEGER PRIMARY KEY (unique), and temperature is a required REAL column.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
def ingest(event):
    i=event["id"]; attempts[i]=attempts.get(i,0)+1
    if i==10 or (i in {3,7} and attempts[i]==1):
        raise RuntimeError("Simulated service failure")
    db.execute("INSERT OR IGNORE INTO telemetry VALUES (?,?)",(i,event["temperature"]))
    db.commit()
for e in events:
    for try_no in range(1,4):
        try:
            ingest(e); log.append((e["id"],try_no,"success")); break
        except RuntimeError:
            log.append((e["id"],try_no,"failed"))
            if try_no==3: dead.append(e)
```

### Detailed explanation — Code cell 2

**Lines 1–2.** ingest reads the event ID and increments its attempts counter, defaulting missing keys to 0.

**Lines 3–4.** Raise a deliberately simulated RuntimeError for ID 10 on every attempt or IDs 3 and 7 on their first attempt only.

**Lines 5–6.** Parameterized INSERT OR IGNORE inserts a new event but ignores duplicate primary keys; commit saves the transaction. A repeated identical event thus has no additional database effect.

**Lines 7–8.** Loop through incoming events and allow up to three attempts for each.

**Lines 9–10.** Try ingestion; record success and break the retry loop if no RuntimeError occurs.

**Lines 11–13.** Catch simulated failure, record the failed attempt, and append to the dead-letter list if the third attempt failed. Continue processing other events.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
summary=pd.read_sql_query("SELECT COUNT(*) AS count,AVG(temperature) AS avg_temperature FROM telemetry",db)
print(summary.to_string(index=False))
print(pd.DataFrame(log,columns=["id","attempt","status"]).to_string(index=False))
print("Dead letters:",dead)
assert summary["count"].iloc[0]==10 and len(dead)==1
db.close()
```

### Detailed explanation — Code cell 3

**Lines 1–2.** Query SQL count and average temperature, then print the summary.

**Lines 3–4.** Show the detailed attempt log and terminal failures.

**Lines 5–6.** Validate 10 unique stored records and one dead-letter event, then close the in-memory database.

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

The output contains 10 unique readings averaging 29.5 °C. IDs 3 and 7 succeed after retry; the duplicate ID 2 does not add another row; ID 10 exhausts retries and is placed in dead letters.

## Extended practice

Add more transient errors and compare retry counts. Add a separate duplicate status so the log distinguishes insertion from deduplication.

## Engineering limitations and deployment considerations

INSERT OR IGNORE can suppress constraint violations other than duplicates; only intended constraints should be handled. The lab has no persistent queue, exponential backoff, distributed transaction, or durable dead-letter storage.


### Original experiment references

- Python standard library — https://docs.python.org/3/library/
- pandas — https://pandas.pydata.org/docs/
- SQLite — https://www.sqlite.org/docs.html
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)


---

## Skill Experiment 26: Development of an End-to-End Intelligent Industrial IoT Monitoring and Predictive Maintenance System

**Workflow:** Simulate twelve machines → create time-aware features → train on separate devices → predict warning scores → store and plot alerts


### Code cell 1 — Original executable Python

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
rng = np.random.default_rng(42)
plt.rcParams.update({"figure.figsize":(9,3.2),"figure.dpi":95,"axes.grid":True})

from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report,confusion_matrix
import sqlite3
rows=[]
for machine in range(12):
    onset=int(rng.integers(55,85))
    for minute in range(100):
        degradation=max(0,minute-(onset-20))
        rows.append({"machine":machine,"minute":minute,
                     "temperature":45+.42*degradation+rng.normal(0,1.2),
                     "vibration":2+.08*degradation+rng.normal(0,.15),
                     "future_fault":int(minute<onset and minute+5>=onset),
                     "already_faulty":int(minute>=onset)})
df=pd.DataFrame(rows)
print("Simulated records:",len(df))
```

### Detailed explanation — Code cell 1

**Line 1.** numpy is imported as np. NumPy supplies arrays, vector operations and pseudo-random generation; np is an alias, not a different library.

**Line 2.** pandas is imported as pd. A DataFrame is a table of named columns, while a Series is one indexed column. pandas helps construct, select, summarize and export sensor data.

**Line 3.** matplotlib.pyplot is imported as plt. pyplot creates figures, axes, line charts and other diagnostic plots inside the notebook.

**Line 4.** default_rng(42) creates an independent NumPy pseudo-random generator. The seed 42 makes generated values repeatable when the code and library behavior are unchanged. It does not make them physically measured values.

**Line 5.** rcParams.update changes notebook plot defaults: figure size 9 × 3.2 inches, resolution 95 dots per inch and grid lines enabled. Explicit figsize later overrides this default.

**Lines 7–9.** Import RandomForestClassifier, evaluation metrics and SQLite.

**Lines 10–13.** Create an empty record list; for each of twelve machine IDs, generate a fault onset minute from integers 55–84, then simulate 100 successive minutes.

**Line 14.** degradation=max(0, minute−(onset−20)) remains zero until twenty minutes before the fault, then grows one unit per minute.

**Lines 15–17.** Append machine/time fields, temperature around 45 °C plus 0.42 per degradation unit and noise, and vibration around 2 plus 0.08 per unit and noise.

**Lines 18–19.** future_fault is 1 only in the five minutes before the fault; already_faulty becomes 1 at onset and stays true. These labels derive from the known simulated onset, not sensor measurements.

**Lines 20–21.** Build the DataFrame and report all 12×100=1200 records.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 2 — Original executable Python

```python
for col in ["temperature","vibration"]:
    df[col+"_mean5"]=df.groupby("machine")[col].transform(lambda x:x.rolling(5,min_periods=1).mean())
    df[col+"_delta"]=df.groupby("machine")[col].diff().fillna(0)
features=["temperature","vibration","temperature_mean5","vibration_mean5","temperature_delta","vibration_delta"]
pre=df[df.already_faulty==0].copy()
train=pre[pre.machine<8]; test=pre[pre.machine>=8].copy()
model=RandomForestClassifier(n_estimators=100,random_state=42,class_weight="balanced").fit(train[features],train.future_fault)
test["risk"]=model.predict_proba(test[features])[:,1]
test["alert"]=(test.risk>=.5).astype(int)
print("Train/test devices:",train.machine.nunique(),test.machine.nunique())
print(confusion_matrix(test.future_fault,test.alert,labels=[0,1]))
print(classification_report(test.future_fault,test.alert,zero_division=0))
```

### Detailed explanation — Code cell 2

**Lines 1–3.** For both numeric sensors, group by machine to compute a trailing five-observation mean and the change from the previous reading. transform aligns results with original rows; fillna(0) treats the first delta as zero.

**Line 4.** Six inputs include the raw sensors, rolling means and deltas. The target, machine ID and future fault timestamp are deliberately not features.

**Lines 5–6.** Restrict the task to pre-fault observations. Split by machine ID: 0–7 for training and 8–11 for testing; this avoids training on early records of a test machine.

**Line 7.** Fit a 100-tree random forest; class_weight='balanced' boosts the influence of the rare warning class. Each tree learns threshold splits and forest votes are combined.

**Lines 8–9.** predict_proba produces class scores; [:,1] selects the positive class score for this binary model. Set alert=1 when the score is at least 0.5.

**Lines 10–12.** Report the counts of unique train/test devices, followed by confusion matrix and class-specific metrics.

*Line numbers refer to the code cell immediately above, starting at 1.*


### Code cell 3 — Original executable Python

```python
db=sqlite3.connect(":memory:")
test.to_sql("risk_events",db,index=False)
print(pd.read_sql_query("SELECT machine, COUNT(*) AS events,SUM(alert) AS alerts FROM risk_events GROUP BY machine",db).to_string(index=False))
view=test[test.machine==8]
fig,axes=plt.subplots(3,1,figsize=(10,7),sharex=True)
axes[0].plot(view.minute,view.temperature); axes[0].set_ylabel("Temp C")
axes[1].plot(view.minute,view.vibration,color="teal"); axes[1].set_ylabel("Vibration")
axes[2].plot(view.minute,view.risk,label="Predicted risk score"); axes[2].axhline(.5,color="red",linestyle="--",label="Threshold")
axes[2].fill_between(view.minute,0,1,where=view.future_fault.astype(bool),alpha=.15,label="True 5-min warning window")
axes[2].set_ylabel("Score"); axes[2].set_xlabel("Simulated minute"); axes[2].legend()
plt.tight_layout(); plt.show()
assert not set(train.machine)&set(test.machine)
db.close()
```

### Detailed explanation — Code cell 3

**Lines 1–3.** Open SQLite, store scored test events as risk_events, and summarize the number of events and alerts for each machine using GROUP BY.

**Lines 4–5.** Select machine 8 and create three shared-time panels.

**Lines 6–7.** Plot its raw temperature and vibration against simulated minute.

**Lines 8–9.** Plot the risk score and threshold; fill the known five-minute pre-fault interval from y=0 to 1 using a Boolean mask, for comparison with the predicted warning.

**Lines 10–11.** Label and display the three aligned panels.

**Lines 12–13.** Assert there is no overlap between train and test machine sets, then close the database.

*Line numbers refer to the code cell immediately above, starting at 1.*


## Detailed interpretation of the output

The stored test matrix is [[241,0],[1,19]]: 241 correct negatives, no false positives, one missed warning sample and 19 correct positives. Accuracy=260/261≈99.62%, positive precision=19/19=100%, recall=19/20=95%, F1≈97.44%. These are sample-level results on synthetic test machines, not proof of real warning reliability.

## Extended practice

Generate more noisy machines and change the score threshold. Evaluate false alarms per machine and the earliest alert before onset, not only per-row accuracy.

## Engineering limitations and deployment considerations

The model learns from a deliberately structured synthetic degradation signal. Its scores are not validated calibrated probabilities. Access to already_faulty is part of the simulated task definition; a real system requires reliable fault-state labels, real independent machine data, monitoring, evaluation of warning latency and deployment controls.


### Original experiment references

- NumPy — https://numpy.org/doc/stable/
- pandas — https://pandas.pydata.org/docs/
- Matplotlib — https://matplotlib.org/stable/
- scikit-learn — https://scikit-learn.org/stable/
- Python standard library — https://docs.python.org/3/library/
- SQLite — https://www.sqlite.org/docs.html
- Google Colab notebook introduction — https://colab.research.google.com/notebooks/intro.ipynb (execution environment, not an open-source cloud service)
