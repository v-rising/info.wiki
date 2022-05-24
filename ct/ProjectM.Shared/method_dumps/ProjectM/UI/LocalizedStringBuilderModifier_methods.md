Type: LocalizedStringBuilderModifier


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LocalizedStringBuilderModifier
	System.Single GetValue(UnityEngine.Object sourceObject)

		if (this.Type != 1)
		    System.String fieldReference = this.FieldReference
		    System.Char[] local3 = new System.Char[1]
		    local3[0] = 46

		    System.String[] stringArray = fieldReference.Split(local3) //(Char[] separator)
		    UnityEngine.Object component = this.Component

		    System.Object valueFromFieldPath = ProjectM.UI.LocalizationStringBuilderResource.GetValueFromFieldPath(sourceObject, component, stringArray) //(Object sourceObject, Object c, String[] fields)

		    if (valueFromFieldPath != 0)

		        if (valueFromFieldPath == 0)

		            if (valueFromFieldPath == 0)

		                if (valueFromFieldPath == 0)
                            goto INSN_18258D308
                        endif
		                return 
		            endif
                    
		            local10 = valueFromFieldPath
		            return local10
		        endif
                
		        local11 = valueFromFieldPath
		        return 
		    endif
            
		    ulong local12 = 0
		    return local12
		endif
        
		System.Single constantValue = this.ConstantValue
		return constantValue
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LocalizedStringBuilderModifier
	System.Void .ctor()

		base..ctor()
		return


