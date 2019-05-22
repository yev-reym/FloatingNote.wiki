<h1> Database Schema </h1>

<h2><code> users </code></h2>

<table style="width:100%">
  <tr>
    <th>attribute</th>
    <th>datatype</th> 
    <th>details</th>
  </tr>
  <tr>
    <td><code>id</code></td>
    <td>integer</td> 
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td><code>username</code></td>
    <td>string</td> 
    <td>not null, indexed, unique</td>
  </tr>
  <tr>
    <td><code>email</code></td>
    <td>string</td> 
    <td>not null, indexed, unique</td>
  </tr>
  <tr>
    <td><code>session_token</code></td>
    <td>string</td> 
    <td>not null, indexed, unique</td>
  </tr>
  <tr>
    <td><code>password_digest</code></td>
    <td>string</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td><code>created_at</code></td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td><code>updated_at</code></td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
</table>


<h2><code> comments </code></h2>

<table style="width:100%">
    <tr>
    <th>attribute</th>
    <th>datatype</th> 
    <th>details</th>
  </tr>
  <tr>
    <td><code>id</code></td>
    <td>integer</td> 
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td><code>content</code></td>
    <td>text</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td><code>track_time_location</code></td>
    <td>time</td> 
    <td>not null, indexed</td>
  </tr>
  <tr>
    <td><code>author_id</code></td>
    <td>integer</td> 
    <td>not null, indexed, foreign key</td>
  </tr>
 <tr>
    <td><code>created_at</code></td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td><code>updated_at</code></td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
</table>


<h2><code> likes </code></h2>

<table style="width:100%">
     <tr>
    <th>attribute</th>
    <th>datatype</th> 
    <th>details</th>
  </tr>
  <tr>
    <td><code>id</code></td>
    <td>integer</td> 
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td><code>author_id</code></td>
    <td>integer</td> 
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td><code>track_id</code></td>
    <td>integer</td> 
    <td>not null, indexed, foreign key</td>
  </tr>
 <tr>
    <td><code>created_at</code></td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td><code>updated_at</code></td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
</table>

<h2><code> tracks </code></h2>

<table style="width:100%">
    <tr>
    <th>attribute</th>
    <th>datatype</th> 
    <th>details</th>
  </tr>
  <tr>
    <td><code>id</code></td>
    <td>integer</td> 
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td><code>artist</code></td>
    <td>string</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td><code>album</code></td>
    <td>string</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td><code>label</code></td>
    <td>string</td> 
    <td>not null</td>
  </tr>
 <tr>
    <td><code>created_at</code></td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td><code>updated_at</code></td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
</table>
