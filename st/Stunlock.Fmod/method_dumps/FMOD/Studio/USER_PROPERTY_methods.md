Type: USER_PROPERTY


	Generated Pseudocode:

	Declaring Type: FMOD.Studio.USER_PROPERTY
	System.Int32 intValue()

		if (this.type == 0)
		    FMOD.Studio.Union_IntBoolFloatString value = this.value
		    return value
		endif
        
		return -1



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.USER_PROPERTY
	System.Boolean boolValue()

		if (this.type == 1)
		    FMOD.Studio.Union_IntBoolFloatString value = this.value
		    return value
		endif
        
		ulong local2 = 0
		return local2



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.USER_PROPERTY
	System.Single floatValue()

		if (this.type == 2)
		    FMOD.Studio.Union_IntBoolFloatString value = this.value
		    return value
		endif
        
		return constant2



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.USER_PROPERTY
	System.String stringValue()

		if (this.type == 3)
		    FMOD.Studio.Union_IntBoolFloatString value = this.value

		    System.String string = FMOD.StringWrapper.op_Implicit()
		    return string
		endif
        
		return ""


