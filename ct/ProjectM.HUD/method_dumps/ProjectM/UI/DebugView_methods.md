Type: DebugView


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugView
	System.Void TrySetReferences()

		System.Type type = base.GetType()

		System.Reflection.FieldInfo[] fields = type.GetFields()
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 length = fields.Length

		if (local5 < length)
		    System.Reflection.FieldInfo fieldInfo = fields[local6]

		    System.Object value = fieldInfo.GetValue(this) //(Object obj)

		    if (value == 0)

		        TMPro.TMP_Text[] componentsInChildren = base.GetComponentsInChildren<TMPro.TMP_Text>(True) //(Boolean includeInactive)
		        ulong local11 = 0

		        if (local11 >= componentsInChildren.Length)
                    goto INSN_182DAA98D
                endif
		        TMPro.TMP_Text tMP_Text = componentsInChildren[local11]

		        System.String name = tMP_Text.name

		        System.String name2 = fieldInfo.Name

		        System.Boolean boolean = System.String.Equals(name, name2) //(String a, String b)

		        if (boolean == False)
		            local11 += 1
		        endwhile
                
		        goto INSN_182DAA9E2
                

		        fieldInfo.SetValue(this, tMP_Text) //(Object obj, Object value)
		    endif
            
		    local6 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugView
	System.Void .ctor()

		base..ctor()
		return


