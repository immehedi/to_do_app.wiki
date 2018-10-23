**Test 1: It should show entries on start-up:**
```
	it('should show entries on start-up', function () {
		// TODO: write test
		var todo = { id: 1, title: 'my todo', completed: false };
		setUpModel([todo]);
		subject.setView('');

		expect(view.render).toHaveBeenCalledWith('showEntries', [todo]);
	});
```