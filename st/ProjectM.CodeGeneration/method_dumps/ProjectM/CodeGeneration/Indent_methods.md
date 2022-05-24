Type: Indent


	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.Indent
	System.Int32 get_TotalSpaces()
		System.Int32 spaces = this.Spaces
		return spaces



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.Indent
	System.Void .ctor(System.Int32 tabs, System.Int32 spaces)
		this.Tabs = tabs
		this.Spaces = spaces
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.Indent
	static ProjectM.CodeGeneration.Indent op_Addition(ProjectM.CodeGeneration.Indent a, ProjectM.CodeGeneration.Indent b)
		a += b
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.Indent
	static ProjectM.CodeGeneration.Indent op_Subtraction(ProjectM.CodeGeneration.Indent a, ProjectM.CodeGeneration.Indent b)
		System.Int32 local2 = a.Tabs
		local2 -= b
		a -= b
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.Indent
	System.String ToString()
		System.Int32 spaces = this.Spaces

		System.String string = .PadLeft(spaces, {'32' (constant value of type System.Char)}) //(Int32 totalWidth, Char paddingChar)
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.Indent
	System.Void ApplyIndentOnRow(System.Text.StringBuilder sb, System.String row)

		[instruction error - managed method being called is null]

		if ( == 0)

		    System.Text.StringBuilder stringBuilder = sb.Append()

		    System.Text.StringBuilder stringBuilder2 = sb.Append(row) //(String value)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.Indent
	System.String IndentText(System.String baseText)

		[instruction error - managed method being called is null]

		if ("" == 0)

		    if (constant10 != 0)

		        System.String string = baseText.Replace("
                ", "
                ") //(String oldValue, String newValue)
		        System.Int64 local6 = 1
		        System.Char[] local7 = new System.Char[1]
		        System.Int64 local8 = 10
		        local7[0] = local8

		        System.String[] stringArray = string.Split(local7) //(Char[] separator)
		        System.Int32 m_stringLength = baseText.m_stringLength
		        System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()
		        local7 += m_stringLength

		        stringBuilder..ctor()
		        ulong local15 = 0
		        System.Int32 length = stringArray.Length

		        if (local15 < length)
		            System.String string2 = stringArray[local15]

		            this.ApplyIndentOnRow(stringBuilder, string2) //(StringBuilder sb, String row)
		            System.Int32 length2 = stringArray.Length

		            if (local15 != length2)
		                  = .

		                System.Text.StringBuilder stringBuilder2 = stringBuilder.Append()
		            endif
                    
		            local15 += 1
		        endif
                

		        stringBuilder.GetObjectData()
		        return constant31
		    endif
            
		    return baseText
		endif
        
		return ""
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.Indent
	static System.Void .cctor()


