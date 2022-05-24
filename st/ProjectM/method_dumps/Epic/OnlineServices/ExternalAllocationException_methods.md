Type: ExternalAllocationException


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ExternalAllocationException
	System.Void .ctor(System.IntPtr address, System.Type type)

		System.String string = .ToString("X") //(String format)

		System.String string2 = System.String.Format("Attempting to allocate '{0}' over externally allocated memory at {1}", type, string) //(String format, Object arg0, Object arg1)

		base..ctor(string2) //(String message)
		return


