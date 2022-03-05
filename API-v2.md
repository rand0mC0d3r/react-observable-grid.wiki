const rows = [
	{},
	...
]


<Grid {...{ rows, headers }}>
	<Grid.Headers>
		{(headers) => <>{headers.map(h => <div>{h.label}</div>)}</> }
	</Grid.Headers>

	<Grid.Rows>
		{(rows) => <>{rows.map(r => <div>{r.label}</div>)}</>}
	</Grid.Rows> 
</Grid>
