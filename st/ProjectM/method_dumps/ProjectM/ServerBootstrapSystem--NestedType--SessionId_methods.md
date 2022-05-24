Type: SessionId


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/SessionId
	System.String ToString()
		System.String string = this._id

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(string) //(String value)

		if (isNullOrEmpty != False)

		    System.String string2 = this.ToString()
		    this._id = string2
		endif
        
		System.String string3 = this._id
		return string3


