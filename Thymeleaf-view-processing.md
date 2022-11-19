To process forms form the HTML views, we need to add a GET mapping that'll load the page and bind it to our model object

	@GetMapping("/")
	public String greetingForm(Model model) {
		model.addAttribute("myAttribute", new MyDataObject());
		return "capture";
	}

Once the page is loaded, the form will receive the values using the tag "th:field" and store them into a variable of our binded object, (id) in this example

`th:field="*{id}"`

It's important to mention that our view needs to call the thymeleaf xmlns

`<html xmlns:th="https://www.thymeleaf.org">`

Then our form will post the input data to our POST mapping, which will process the passed object so we can process it

	@PostMapping("/capture")
	public String greetingSubmit(@ModelAttribute MyDataObject data, Model model) {
		/**
		 * Business logic goes here
		 */
		model.addAttribute("myAttribute", data);
		return "result";
	}

