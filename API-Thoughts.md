Welcome to the react-observable-grid wiki!

```
 <GridProvider {...{ rows, headers }}>
	<UiColumns />
	<HeadlessDebugging>{items => <div>{JSON.stringify(items)}</div>}</HeadlessDebugging>

	<HeadlessContainer>
		<HeadlessRowList />
	</HeadlessContainer>
	<HeadlessActionButtons>{({ total, filtered, selectedIndex, goToTop, goToSelectedIndex }) => <>
	<ActionButtons {...{total, filtered, selectedIndex, goToTop, goToSelectedIndex}} />
	</>}</HeadlessActionButtons>
</GridProvider>
```

```
 <GridProvider {...{ rows, headers }}>
	<UiColumns />
	<UtilsDebugging>{items => <div>{JSON.stringify(items)}</div>}</UtilsDebugging>

	<HeadlessContainer>
		<HeadlessRowList />
	</HeadlessContainer>
	<HeadlessActionButtons>{({ total, filtered, selectedIndex, goToTop, goToSelectedIndex }) => <>
	<ActionButtons {...{total, filtered, selectedIndex, goToTop, goToSelectedIndex}} />
	</>}</HeadlessActionButtons>
</GridProvider>
```


Debugging

```
<UtilsDebugging>{items => <div>{JSON.stringify(items)}</div>}</UtilsDebugging>

```