<h2>:mag: Vulnerabilities of <code>my-spring-app:latest</code></h2>

<details open="true"><summary>:package: Image Reference</strong> <code>my-spring-app:latest</code></summary>
<table>
<tr><td>digest</td><td><code>sha256:6a65e2bab49b22f980636d89966c7551835c9d765fb567460f7690fb70131483</code></td><tr><tr><td>vulnerabilities</td><td><img alt="critical: 0" src="https://img.shields.io/badge/critical-0-lightgrey"/> <img alt="high: 4" src="https://img.shields.io/badge/high-4-e25d68"/> <img alt="medium: 2" src="https://img.shields.io/badge/medium-2-fbb552"/> <img alt="low: 1" src="https://img.shields.io/badge/low-1-fce1a9"/> <!-- unspecified: 0 --></td></tr>
<tr><td>platform</td><td>linux/arm64</td></tr>
<tr><td>size</td><td>132 MB</td></tr>
<tr><td>packages</td><td>246</td></tr>
</table>
</details></table>
</details>

<table>
<tr><td valign="top">
<details><summary><img alt="critical: 0" src="https://img.shields.io/badge/C-0-lightgrey"/> <img alt="high: 4" src="https://img.shields.io/badge/H-4-e25d68"/> <img alt="medium: 2" src="https://img.shields.io/badge/M-2-fbb552"/> <img alt="low: 1" src="https://img.shields.io/badge/L-1-fce1a9"/> <!-- unspecified: 0 --><strong>stdlib</strong> <code>1.27.3</code> (golang)</summary>

<small><code>pkg:golang/stdlib@1.27.3</code></small><br/>
<a href="https://scout.docker.com/v/CVE-2026-97050?s=golang&n=stdlib&t=golang&vr=%3E%3D1.27.0-0%2C%3C1.27.5"><img alt="high : CVE--2026--97050" src="https://img.shields.io/badge/CVE--2026--97050-lightgrey?label=high%20&labelColor=e25d68"/></a> 

<table>
<tr><td>Affected range</td><td><code>>=1.27.0-0<br/><1.27.5</code></td></tr>
<tr><td>Fixed version</td><td><code>1.27.5</code></td></tr>
<tr><td>EPSS Score</td><td><code>1.142%</code></td></tr>
<tr><td>EPSS Percentile</td><td><code>68th percentile</code></td></tr>
</table>

<details><summary>Description</summary>
<blockquote>

When using the ReportErrorsWithLegacySemantics(true) option (always set by encoding/json, off by default in encoding/json/v2), a malicious input could cause decoding to construct a large number of error values, leading to CPU and/or memory consumption disproportionate to the input size.

</blockquote>
</details>

<a href="https://scout.docker.com/v/CVE-2026-97048?s=golang&n=stdlib&t=golang&vr=%3E%3D1.27.0-0%2C%3C1.27.5"><img alt="high : CVE--2026--97048" src="https://img.shields.io/badge/CVE--2026--97048-lightgrey?label=high%20&labelColor=e25d68"/></a> 

<table>
<tr><td>Affected range</td><td><code>>=1.27.0-0<br/><1.27.5</code></td></tr>
<tr><td>Fixed version</td><td><code>1.27.5</code></td></tr>
<tr><td>EPSS Score</td><td><code>1.142%</code></td></tr>
<tr><td>EPSS Percentile</td><td><code>68th percentile</code></td></tr>
</table>

<details><summary>Description</summary>
<blockquote>

A maliciously-crafted Content-Type or Content-Disposition header could cause excessive allocations in parsing, by including large numbers of unused RFC 2231 continuation parameters. This affects net/http.Request form parsing, net/http/httputil.ReverseProxy, and mime/multipart.Reader.

</blockquote>
</details>

<a href="https://scout.docker.com/v/CVE-2026-97047?s=golang&n=stdlib&t=golang&vr=%3E%3D1.27.0-0%2C%3C1.27.5"><img alt="high : CVE--2026--97047" src="https://img.shields.io/badge/CVE--2026--97047-lightgrey?label=high%20&labelColor=e25d68"/></a> 

<table>
<tr><td>Affected range</td><td><code>>=1.27.0-0<br/><1.27.5</code></td></tr>
<tr><td>Fixed version</td><td><code>1.27.5</code></td></tr>
<tr><td>EPSS Score</td><td><code>1.254%</code></td></tr>
<tr><td>EPSS Percentile</td><td><code>71st percentile</code></td></tr>
</table>

<details><summary>Description</summary>
<blockquote>

A malicious backend returning a very large number of trailers could cause excessive consumption in ReverseProxy, due to inefficient trailer deduplication in the net/http server. The server now handles deduplication of large numbers of trailers more efficiently.

</blockquote>
</details>

<a href="https://scout.docker.com/v/CVE-2026-97044?s=golang&n=stdlib&t=golang&vr=%3E%3D1.27.0-0%2C%3C1.27.5"><img alt="high : CVE--2026--97044" src="https://img.shields.io/badge/CVE--2026--97044-lightgrey?label=high%20&labelColor=e25d68"/></a> 

<table>
<tr><td>Affected range</td><td><code>>=1.27.0-0<br/><1.27.5</code></td></tr>
<tr><td>Fixed version</td><td><code>1.27.5</code></td></tr>
<tr><td>EPSS Score</td><td><code>1.254%</code></td></tr>
<tr><td>EPSS Percentile</td><td><code>71st percentile</code></td></tr>
</table>

<details><summary>Description</summary>
<blockquote>

Conversion of Unicode hostnames to ASCII did not limit the maximum size of DNS labels, resulting in potential excessive CPU consumption while processing a long, invalid hostname. IDNA processing now checks the length of labels for validity before conversion.

</blockquote>
</details>

<a href="https://scout.docker.com/v/CVE-2026-97054?s=golang&n=stdlib&t=golang&vr=%3E%3D1.27.0-0%2C%3C1.27.4"><img alt="medium : CVE--2026--97054" src="https://img.shields.io/badge/CVE--2026--97054-lightgrey?label=medium%20&labelColor=fbb552"/></a> 

<table>
<tr><td>Affected range</td><td><code>>=1.27.0-0<br/><1.27.4</code></td></tr>
<tr><td>Fixed version</td><td><code>1.27.4</code></td></tr>
<tr><td>EPSS Score</td><td><code>0.479%</code></td></tr>
<tr><td>EPSS Percentile</td><td><code>43rd percentile</code></td></tr>
</table>

<details><summary>Description</summary>
<blockquote>

For HTTP/1 servers, when MaxBytesReader's limit is exceeded, "Connection: close" header is automatically set without synchronization, which might race with another header being set explicitly in the server handler. As a result, an HTTP/1 server that utilizes MaxBytesReader or MaxBytesHandler can crash due to runtime panic if its handler reads the request body concurrently with writing the response header.

</blockquote>
</details>

<a href="https://scout.docker.com/v/CVE-2026-97049?s=golang&n=stdlib&t=golang&vr=%3E%3D1.27.0-0%2C%3C1.27.5"><img alt="medium : CVE--2026--97049" src="https://img.shields.io/badge/CVE--2026--97049-lightgrey?label=medium%20&labelColor=fbb552"/></a> 

<table>
<tr><td>Affected range</td><td><code>>=1.27.0-0<br/><1.27.5</code></td></tr>
<tr><td>Fixed version</td><td><code>1.27.5</code></td></tr>
<tr><td>EPSS Score</td><td><code>1.003%</code></td></tr>
<tr><td>EPSS Percentile</td><td><code>65th percentile</code></td></tr>
</table>

<details><summary>Description</summary>
<blockquote>

A Content-Disposition header containing a small field and/or file name in a long header value (filled with spaces or other parameters) pinned the entire header in memory while only counting the field and file name against parsing limits.

</blockquote>
</details>

<a href="https://scout.docker.com/v/CVE-2026-97053?s=golang&n=stdlib&t=golang&vr=%3E%3D1.27.0-0%2C%3C1.27.5"><img alt="low : CVE--2026--97053" src="https://img.shields.io/badge/CVE--2026--97053-lightgrey?label=low%20&labelColor=fce1a9"/></a> 

<table>
<tr><td>Affected range</td><td><code>>=1.27.0-0<br/><1.27.5</code></td></tr>
<tr><td>Fixed version</td><td><code>1.27.5</code></td></tr>
<tr><td>EPSS Score</td><td><code>0.731%</code></td></tr>
<tr><td>EPSS Percentile</td><td><code>56th percentile</code></td></tr>
</table>

<details><summary>Description</summary>
<blockquote>

Under certain circumstances, an HTTPS proxy could observe the content of HTTPS requests sent by a net/http client. If the client is configured to use an https:// proxy, and the client sends an unencrypted HTTP request to some target host via the proxy, the encrypted connection to the proxy was improperly placed in the client connection pool under the address of the target host. A subsequent encrypted HTTPS request to that target would then be sent directly to the proxy.

</blockquote>
</details>
</details></td></tr>
</table>

