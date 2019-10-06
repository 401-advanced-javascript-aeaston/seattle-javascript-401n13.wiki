The form’s structure is similar to those of the usual HTML forms. However, each input element gets a component of its own, which we call dumb components. The container component is responsible for maintaining the state. The difference is, we're using a callback function to handle form events and then using the container’s state to store the form data. This gives your component better control over the form control elements and the form data.

The callback function is triggered on events, including change of form control values, or on form submission. The function then pushes the form values into the local state of the component and the data is then said to be controlled by the component. Because we are using the value attribute on the form element, the value displayed will be the value of this.state.value.

There is another technique, popularly known as uncontrolled components, for creating input forms. This is more like traditional HTML forms because the input form data is stored inside the DOM and not within the component. Elements like <input>and <textarea> maintain their own state, which they update when the input values change. You can query the DOM for the value of an input field using a ref.

React's composition model lets you organize your React components into smaller reusable code. Each component exists as an independent functional unit and an hierarchy of components can be used to represent a specific feature. This structure works particularly well with forms. You can create custom components for <input>, <textarea>, <select>, etc. and reuse them to compose a FormContainer component.

The <Input /> component displays a one-line input field. The input type could be either text or number. Let's have a look at the props that we need to create an <Input /> component.

type — The type prop determines whether the input field rendered is of type, text, or number. For instance, if the value of type is equal to number, then <input type="number" /> will be rendered. Otherwise, <input type="text" /> gets rendered.

title — The value of the title prop will be displayed as a label of that particular field.

name — This is the name attribute for the input.

value — The value (either text or number) that should be displayed inside the input field. You can use this prop to give default value.

placeholder — An optional string that you can pass so that the input field displays a placeholder text.

handleChange — A control function that gets triggered when the input control element's value changes. The function then updates the state of the parent component and passes the new value through the value prop.

<Select />
The <Select /> component displays a list of drop-down items. Usually, there will be a placeholder text or a default value for the drop-down. Here are the props for the <Select />:

title — The value of the title prop be displayed as label of the <select> element.

name — The name attribute for the <select> element.

options — An array of available options. For instance, we are using the <select /> to display a drop-down list of gender options.

value — The value prop can be used to set the default value of the field.

placeholder — A short string that populates the first <option> tag.

handleChange — A control function that gets triggered when the input control element's value changes. The function then updates the state of the parent component and passes the new value through the value prop.

<CheckBox/>
Checkboxes might appear a bit more complicated because arrays are involved. But both <CheckBox> and <Select> are similar in terms of props. The major difference lies in how the state is updated. Let's have a look at the props first.

title — Already covered.

name — Already covered.

options — An array of available options. The array is usually composed of strings that end up being the label and the value of each checkbox.

selectedOptions — An array of selected values. If the user had selected certain choices beforehand, the selectedOptions array would be populated with those values. This is synonymous to the <Select /> component's value prop.

handleChange — Already covered.

<TextArea />
This is fairly similar to the <Input /> component that we created earlier. The <textarea /> element should accept additional props for rows and columns. The code for the TextArea component is available in the sandbox demo for reference.

<Button />
Buttons are easiest of the lot. You can keep the <Button /> component fairly simple and easy. Here is are the list of props that a button requires:

title — Text for the button.

action — Callback function

style — Style objects can be passed as props.