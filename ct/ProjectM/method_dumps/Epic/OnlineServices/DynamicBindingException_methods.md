Type: DynamicBindingException


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.DynamicBindingException
	System.Void .ctor(System.String bindingName)

		System.String string = System.String.Format("Failed to hook dynamic binding for '{0}'", bindingName) //(String format, Object arg0)

		base..ctor(string) //(String message)
		return


