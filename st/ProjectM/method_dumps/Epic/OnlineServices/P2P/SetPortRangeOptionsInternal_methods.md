Type: SetPortRangeOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.SetPortRangeOptionsInternal
	System.Void set_Port(System.UInt16 value)
		this.m_Port = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.SetPortRangeOptionsInternal
	System.Void set_MaxAdditionalPortsToTry(System.UInt16 value)
		this.m_MaxAdditionalPortsToTry = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.SetPortRangeOptionsInternal
	System.Void Set(Epic.OnlineServices.P2P.SetPortRangeOptions other)

		if (other != 0)
		    System.UInt16 Port = other.<Port>k__BackingField
		    this.m_Port = Port
		    System.UInt16 MaxAdditionalPortsToTry = other.<MaxAdditionalPortsToTry>k__BackingField
		    this.m_MaxAdditionalPortsToTry = MaxAdditionalPortsToTry
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.SetPortRangeOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_Port = local2
		          = other.
		        this.m_MaxAdditionalPortsToTry = local2
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.SetPortRangeOptionsInternal
	System.Void Dispose()


