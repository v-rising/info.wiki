Type: InputFieldValidation


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InputFieldValidation
	static System.Boolean Validate(TMPro.TMP_InputField inputField, StunLocalization.LocalizationKey errorAllSpaces, StunLocalization.LocalizationKey& error)
		System.String m_Text = inputField.m_Text

		[instruction error - managed method being called is null]

		if ( == 0)
		    System.String m_Text2 = inputField.m_Text

		    System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(m_Text2) //(String value)

		    if (isNullOrWhiteSpace == False)
		        ulong local8 = 0
		        error.Key = local8
		        error. = local8
		        return True
		    endif
            
		    ulong local9 = 0
		    error.Key = constant7
		    return local9
		endif
        
		ulong local10 = 0
		error.Key = local10
		error. = local10
		return local10
		throw new System.NullReferenceException()


