Type: VivoxApiException


	Generated Pseudocode:

	Declaring Type: VivoxUnity.VivoxApiException
	System.Void set_StatusCode(System.Int32 value)
		this.<StatusCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VivoxApiException
	System.Void set_RequestId(System.String value)
		this.<RequestId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VivoxApiException
	System.Void .ctor(System.Int32 statusCode)

		System.String errorString = VivoxUnity.VivoxApiException.GetErrorString(statusCode) //(Int32 statusCode)

		System.String string = System.String.Format("{0} ({1})", errorString, errorString) //(String format, Object arg0, Object arg1)

		base..ctor(string) //(String message)
		this.<StatusCode>k__BackingField = statusCode
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VivoxApiException
	System.Void .ctor(System.Int32 statusCode, System.String requestId)

		System.String errorString = VivoxUnity.VivoxApiException.GetErrorString(statusCode) //(Int32 statusCode)

		System.String string = System.String.Format("{0} ({1})", errorString, errorString) //(String format, Object arg0, Object arg1)

		base..ctor(string) //(String message)
		this.<StatusCode>k__BackingField = statusCode
		this.<RequestId>k__BackingField = requestId
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VivoxApiException
	static System.String GetErrorString(System.Int32 statusCode)

		if (statusCode > -1001)
		else
		endif
        
		return constant39


