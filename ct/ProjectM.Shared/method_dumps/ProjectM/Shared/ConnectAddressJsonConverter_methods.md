Type: ConnectAddressJsonConverter


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.ConnectAddressJsonConverter
	Stunlock.Network.ConnectAddress ReadJson(Newtonsoft.Json.JsonReader reader, System.Type objectType, Stunlock.Network.ConnectAddress existingValue, System.Boolean hasExistingValue, Newtonsoft.Json.JsonSerializer serializer)
		ulong local6 = 0

		System.Boolean isDefined = objectType.IsDefined()
		ulong local8 = 0

		if (isDefined != False)

		    if (isDefined == False)
                goto INSN_182D2852A
            endif
		endif
        

		System.Boolean boolean = Stunlock.Network.ConnectAddress.TryParse(local8, local6) //(String connectURL, ConnectAddress& connectData)

		if (boolean != False)
            goto INSN_182D2850C
        endif

		Stunlock.Network.ConnectAddress invalid = Stunlock.Network.ConnectAddress.Invalid
		  = invalid.
		this. = constant14
		System.Byte byte0028 = invalid.Address.bytes.byte0028
		this. = 
		this. = byte0028
		return this

		INSN_182D2850C:
		throw new System.NullReferenceException()

		INSN_182D2852A:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.ConnectAddressJsonConverter
	System.Void WriteJson(Newtonsoft.Json.JsonWriter writer, Stunlock.Network.ConnectAddress value, Newtonsoft.Json.JsonSerializer serializer)

		System.String string = value.ToString()

		writer.WriteValue(string) //(String value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.ConnectAddressJsonConverter
	System.Void .ctor()

		base..ctor()
		return


