###Arrays of objects

	<script>
		var input = [
			{
				"key1": "value1_key1",
				"key2": "value1_key2",
				//...
			},
			{
				"key1": "value2_key1",
				"key2": "value2_key2",
				//...
			},
			//...
		];
	</script>

###Arrays of arrays

	<script>
		var input = [
			["key1", "key2"],
			["value1_key1", "value1_key2"],
			["value2_key1", "value2_key2"],
			//...
		];
	</script>

###Functions that call back

	<script>
		var input = function(callback) {
			callback({
				"key1": "value1_key1",
				"key2": "value1_key2",
				//...
			});
			callback({
				"key1": "value2_key1",
				"key2": "value2_key2",
				//...
			};
			//...
		};
	</script>

###jQuery References to Simple Tables

	<script>
		var input = $("#input");
	</script>

	<table id="input">
		<thead>
			<tr>
				<th>key1</th>
				<th>key2</th>
				<!-- etc... -->
			</tr>
		</thead>
		<tbody>
			<tr>
				<td>value1_key1</td>
				<td>value1_key2</td>
			</tr>
			<tr>
				<td>value2_key1</td>
				<td>value2_key2</td>
			</tr>
				<!-- etc... -->
		</tbody>
	</table>
