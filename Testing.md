**Test Case 1: It should show entries on start-up:**
```
	it('should show entries on start-up', function () {
		// TODO: write test
		var todo = { id: 1, title: 'my todo', completed: false };
		setUpModel([todo]);
		subject.setView('');

		expect(view.render).toHaveBeenCalledWith('showEntries', [todo]);
	});
```
**Test Case 2: It should show active entries:**
```
	it('should show active entries', function () {
		// TODO: write test

		var todo = { id: 1, title: 'my todo', completed: false };
		setUpModel([todo]);
		spyOn(subject,'showActive');
		subject.setView('#/active');

		expect(subject.showActive).toHaveBeenCalled();
	});
```
**Test Case 3: It should show completed entries:**
```
	it('should show completed entries', function () {
		// TODO: write test

		var todo = { id: 1, title: 'my todo', completed: true };
		setUpModel([todo]);
		spyOn(subject, 'showCompleted');
		subject.setView('#/completed');

		expect(subject.showCompleted).toHaveBeenCalled();
	});
```
**Test Case 4: It should highlight "All" filter by default:**
```
	it('should highlight "All" filter by default', function () {
		// TODO: write test	
		
		var todo = { title: 'my todo' };
		setUpModel([todo]);

		subject.setView('');

		expect(view.render).toHaveBeenCalledWith('showEntries', [todo]);
	});
```
**Test Case 5: It should highlight "Active" filter when switching to active view:**
```
	it('should highlight "Active" filter when switching to active view', function () {
		// TODO: write test

		var todo = { id: 1, title: 'my todo', completed: false };
		setUpModel([todo]);
		subject.setView('#/active');

		expect(view.render).toHaveBeenCalledWith('showEntries', [todo]);
	});
```
**Test Case 6: It should toggle all todos to completed:**
```
	it('should toggle all todos to completed', function () {
		// TODO: write test		

		var todo = { id: 42, title: 'my todo', completed: false };
		setUpModel([todo]);
		subject.setView('');

		view.trigger('itemToggle', { id: 42, completed: true });

		expect(view.render).toHaveBeenCalledWith('elementComplete', { id: 42, completed: true });
	});
```
**Test Case 7: It should update the view:**
```
	it('should update the view', function () {
		// TODO: write test

		var todo = { id: 42, title: 'my todo', completed: true };
		setUpModel([todo]);
		subject.setView('');

		expect(view.render).toHaveBeenCalledWith('toggleAll', {
			checked: true
		});
	});
```
**Test Case 8: It should add a new todo to the model:**
```
	it('should add a new todo to the model', function () {
		// TODO: write test

		setUpModel([]);
		subject.setView('');

		view.trigger('newTodo', 'my new todo');

		expect(model.create).toHaveBeenCalledWith('my new todo', jasmine.any(Function));
	});
```
**Test Case 9: It should remove an entry from the model:**
```
	it('should remove an entry from the model', function () {
		// TODO: write test

		var todo = { id: 42, title: 'my todo', completed: false };
		setUpModel([todo]);

		subject.setView('');
		view.trigger('itemRemove', { id: 42 });

		expect(model.remove).toHaveBeenCalledWith(42, jasmine.any(Function));
	});
```
