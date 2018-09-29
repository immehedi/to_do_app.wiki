# This is the heading
## This is subheading

       ` Controller.prototype.showAll = function () {`
		`var self = this;`
		`self.model.read(function (data) {`
			`self.view.render('showEntries', data);`
		`});`
	`};`


