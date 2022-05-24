Type: CodeHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeHelper
	static System.String AddEndlIfNotEmpty(System.String text)
		ulong local1 = 0

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(text) //(String value)

		if (isNullOrEmpty == False)
		      = .

		    System.String string = System.String.Concat(text, local1) //(String str0, String str1)
		    return string
		endif
        
		return ""



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeHelper
	static System.Boolean TryFindSection(System.String headerTemplate, System.String footerTemplate, System.String id, System.String originalText, System.String& contents, System.String& indentedContents, System.String& fullContents, ProjectM.CodeGeneration.Indent& indent)
		ProjectM.CodeGeneration.Indent none = ProjectM.CodeGeneration.Indent.None

		System.String string = headerTemplate.Replace("{ID}", id) //(String oldValue, String newValue)

		System.String string2 = footerTemplate.Replace("{ID}", id) //(String oldValue, String newValue)

		System.Int32 int32 = originalText.IndexOf(string) //(String value)

		System.Int32 int322 = originalText.IndexOf(string2) //(String value)

		if (int32 != -1)

		    if (int322 != -1)
		        ulong local17 = 0
		        System.Int32 local18 = int32 - 1
		        System.Int32 1 = 1

		        System.Char chars = originalText.Chars

		        if (chars == constant27)
		             += 1
		        endif
                
		        System.Int64 local21 = 32
		        ulong local23 = 0

		        System.String string3 = local23.CreateString(local21, local17) //(Char c, Int32 count)

		        System.String string4 = System.String.Concat(string3, string) //(String str0, String str1)

		        System.String string5 = System.String.Concat(string3, string2) //(String str0, String str1)
		        int32 -= local17
		        int322 -= local17
		        System.Int32 m_stringLength = string5.m_stringLength

		        System.String string6 = originalText.Substring(int322, m_stringLength) //(Int32 startIndex, Int32 length)

		        System.Boolean boolean = System.String.op_Inequality(string6, string5) //(String a, String b)

		        if (boolean != False)
                    goto INSN_18452AA63
                endif
		        System.Int32 m_stringLength2 = string5.m_stringLength
		        m_stringLength2 -= int32
		        m_stringLength2 += int322

		        System.String string7 = originalText.Substring(int32, m_stringLength2) //(Int32 startIndex, Int32 length)

		        System.String string8 = System.String.Concat(string4, "
                ") //(String str0, String str1)

		        System.Boolean boolean2 = originalText.StartsWith(string8) //(String value)

		        if (boolean2 != False)
                    goto INSN_18452A6DE
                endif

		        System.String string9 = System.String.Concat(string4, "
                ") //(String str0, String str1)

		        System.Boolean boolean3 = originalText.StartsWith(string9) //(String value)
		        System.Int32 m_stringLength3 = string4.m_stringLength

		        if (boolean3 == False)
                    goto INSN_18452A6ED
                endif
		        m_stringLength3 += 1

		        INSN_18452A6DE:
		          = m_stringLength3.
		        m_stringLength3 += 2

		        INSN_18452A6ED:

		        System.String string10 = System.String.Concat("
                ", string5) //(String str0, String str1)

		        System.Boolean boolean4 = originalText.EndsWith(string10) //(String value)

		        if (boolean4 != False)
                    goto INSN_18452A754
                endif

		        System.String string11 = System.String.Concat("
                ", string5) //(String str0, String str1)
		        ulong local52 = 0

		        System.Boolean boolean5 = originalText.EndsWith(string11) //(String value)
		        System.Int32 m_stringLength4 = string5.m_stringLength

		        if (boolean5 == False)
                    goto INSN_18452A75A
                endif
		        m_stringLength4 += 1

		        INSN_18452A754:
		        System.Int32 m_stringLength5 = string5.m_stringLength
		        m_stringLength5 += 2

		        INSN_18452A75A:
		          = boolean5.
		        local52 -= m_stringLength5
		        local52 -= m_stringLength3

		        System.String string12 = .Substring(m_stringLength3, local52) //(Int32 startIndex, Int32 length)

		        System.String string13 = .Replace("
                ", "
                ") //(String oldValue, String newValue)
		        System.Int64 local60 = 1
		        System.Char[] local61 = new System.Char[1]
		        System.Int64 local62 = 10
		        local61[0] = local62

		        System.String[] stringArray = string13.Split(local61) //(Char[] separator)
		        System.Int32 length = stringArray.Length

		        if (local17 >= length)
                    goto INSN_18452A93A
                endif
		        System.String string14 = stringArray[local17]

		        System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(string14) //(String value)

		        if (isNullOrWhiteSpace != False)
                    goto INSN_18452A8D0
                endif
		        System.String string15 = stringArray[local17]

		        System.Boolean boolean6 = string15.StartsWith(string3) //(String value)

		        if (boolean6 == False)
                    goto INSN_18452A9D5
                endif
		        System.String string16 = stringArray[local17]
		        System.Int32 m_stringLength6 = string3.m_stringLength
		        ulong local75 = 0

		        System.String string17 = string16.Remove(local75, m_stringLength6) //(Int32 startIndex, Int32 count)

		        INSN_18452A8D0:

		        System.String string18 = System.String.Concat("", "") //(String str0, String str1)
		        System.Int32 length2 = stringArray.Length

		        if (local17 == length2)
                    goto INSN_18452A931
                endif
		          = .

		        System.String string19 = System.String.Concat(string18, "") //(String str0, String str1)

		        INSN_18452A931:
		        local17 += 1

		        INSN_18452A93A:
		        System.Int64 local82 = 1
		        return local82
		    endif
            
		    throw new System.NullReferenceException()

		    INSN_18452A9D5:

		    System.String string20 = System.String.Concat()
		    System.Exception exception = new System.Exception()

		    exception..ctor(string20) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeHelper
	static System.Void Append(System.String& text, ProjectM.CodeGeneration.ICodePart row)

		if (row != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (row != 0)
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( == CodeGenCommandWrapper)
		        else
		            ulong local4 = 0
		        endif
                

		        if (row == 0)
                    goto INSN_184529949
                endif
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( != CodeGenCommandWrapper)
                    goto INSN_184529831
                endif

		        INSN_184529831:
		        ulong local5 = 0

		        if (row == 0)
                    goto INSN_184529940
                endif
		          = row.

		        if (local5 == 0)
                    goto INSN_184529896
                endif

		        if (local5 != 1)
                    goto INSN_18452992F
                endif

		        System.String string = ProjectM.CodeGeneration.CodeHelper.AddEndlIfNotEmpty()
		        text. = string

		        INSN_184529896:
		          = .

		        System.String string2 = System.String.Concat()
		        text. = string2
		    endif
            

		    [instruction error - managed method being called is null]

		    System.String string3 = System.String.Concat()
		    text. = string3

		    INSN_18452992F:
		    return
		    throw new System.NullReferenceException()

		    INSN_184529949:



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeHelper
	static System.String ToLocalVariable(System.String variableName)

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(variableName) //(String value)

		if (isNullOrEmpty == False)
		    ulong local4 = 0
		    System.Int32 1 = 1

		    System.String string = variableName.Substring(local4, 1) //(Int32 startIndex, Int32 length)

		    System.String string2 = string.ToLower()

		    if (variableName.m_stringLength != 1)
		        System.Int32 1 = 1

		        System.String string3 = variableName.Substring(1) //(Int32 startIndex)

		        System.String string4 = System.String.Concat(string2, string3) //(String str0, String str1)
		    endif
            
		    return string2
		endif
        
		return variableName
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeHelper
	static System.String ToPrimitiveValue(System.Object value)

		if (value != 0)

		    System.String string = value.ToString()

		    System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(string) //(String value)

		    if (isNullOrEmpty == False)
		        ulong local5 = 0
		        System.Int32 1 = 1

		        System.String string2 = string.Substring(local5, 1) //(Int32 startIndex, Int32 length)

		        System.String string3 = string2.ToLower()

		        if (string.m_stringLength == 1)
                    goto INSN_18452A3F4
                endif
		        System.Int32 1 = 1

		        System.String string4 = string.Substring(1) //(Int32 startIndex)

		        System.String string5 = System.String.Concat(string3, string4) //(String str0, String str1)
		    else
		    endif
            

		    System.String string6 = string.Replace({'44' (constant value of type System.Char)}, null) //(Char oldChar, Char newChar)
		    return string6
		endif
        
		return "null"
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeHelper
	static System.String GetNiceName(System.String typeName)

		if (typeName != 0)
		    ulong local1 = 0

		    if (local1 < typeName.m_stringLength)

		        System.Char chars = typeName.Chars
		        System.Int64 local4 = chars * 0x1000193
		        local1 += 1
		    endif
            

		    if (0x811C9DC5 <= 0x604F4858)
                goto INSN_184529CFF
            endif

		    if (0x811C9DC5 <= 0xCB39993F)
                goto INSN_184529C1F
            endif

		    if (0x811C9DC5 <= 0xE58E64DA)
                goto INSN_184529BB3
            endif

		    if (0x811C9DC5 != 0xEC95435F)
                goto INSN_184529B7B
            endif

		    System.Boolean boolean = System.String.Equals(typeName, "Boolean") //(String a, String b)

		    if (boolean == False)
                goto INSN_184529E70
            endif
		    return "bool"

		    INSN_184529B7B:

		    if (constant44 != 0xF1776509)
                goto INSN_184529E70
            endif

		    System.Boolean boolean2 = System.String.Equals(typeName, "Single") //(String a, String b)

		    if (boolean2 == False)
                goto INSN_184529E70
            endif
		    return "float"

		    INSN_184529BB3:

		    if (constant49 != 0xD2EC146C)
                goto INSN_184529BE7
            endif

		    System.Boolean boolean3 = System.String.Equals(typeName, "UInt32") //(String a, String b)

		    if (boolean3 == False)
                goto INSN_184529E70
            endif
		    return "uint"

		    INSN_184529BE7:

		    if (constant54 != 0xE58E64DA)
                goto INSN_184529E70
            endif

		    System.Boolean boolean4 = System.String.Equals(typeName, "Object") //(String a, String b)

		    if (boolean4 == False)
                goto INSN_184529E70
            endif
		    return "object"

		    INSN_184529C1F:

		    if (constant59 <= 0xA19A545F)
                goto INSN_184529C93
            endif

		    if (constant59 != 0xA5AAF4EC)
                goto INSN_184529C5B
            endif

		    System.Boolean boolean5 = System.String.Equals(typeName, "Decimal") //(String a, String b)

		    if (boolean5 == False)
                goto INSN_184529E70
            endif
		    return "decimal"

		    INSN_184529C5B:

		    if (constant65 != 0xCB39993F)
                goto INSN_184529E70
            endif

		    System.Boolean boolean6 = System.String.Equals(typeName, "Byte") //(String a, String b)

		    if (boolean6 == False)
                goto INSN_184529E70
            endif
		    return "byte"

		    INSN_184529C93:

		    if (constant70 != 0x8E464C28)
                goto INSN_184529CC7
            endif

		    System.Boolean boolean7 = System.String.Equals(typeName, "Double") //(String a, String b)

		    if (boolean7 == False)
                goto INSN_184529E70
            endif
		    return "double"

		    INSN_184529CC7:

		    if (constant75 != 0xA19A545F)
                goto INSN_184529E70
            endif

		    System.Boolean boolean8 = System.String.Equals(typeName, "Int32") //(String a, String b)

		    if (boolean8 == False)
                goto INSN_184529E70
            endif
		    return "int"

		    INSN_184529CFF:

		    if (constant80 <= 0x298E5E84)
                goto INSN_184529DEB
            endif

		    if (constant80 <= 0x4EE6C772)
                goto INSN_184529D7F
            endif

		    if (constant80 != 0x4EF81093)
                goto INSN_184529D47
            endif

		    System.Boolean boolean9 = System.String.Equals(typeName, "UInt64") //(String a, String b)

		    if (boolean9 == False)
                goto INSN_184529E70
            endif
		    return "ulong"

		    INSN_184529D47:

		    if (constant87 != 0x604F4858)
                goto INSN_184529E70
            endif

		    System.Boolean boolean10 = System.String.Equals(typeName, "String") //(String a, String b)

		    if (boolean10 == False)
                goto INSN_184529E70
            endif
		    return "string"

		    INSN_184529D7F:

		    if (constant92 != 0x2D9FADF1)
                goto INSN_184529DB3
            endif

		    System.Boolean boolean11 = System.String.Equals(typeName, "Int16") //(String a, String b)

		    if (boolean11 == False)
                goto INSN_184529E70
            endif
		    return "short"

		    INSN_184529DB3:

		    if (constant97 != 0x4EE6C772)
                goto INSN_184529E70
            endif

		    System.Boolean boolean12 = System.String.Equals(typeName, "UInt16") //(String a, String b)

		    if (boolean12 == False)
                goto INSN_184529E70
            endif
		    return "ushort"

		    INSN_184529DEB:

		    if (constant102 != 0x19402A08)
                goto INSN_184529E1B
            endif

		    System.Boolean boolean13 = System.String.Equals(typeName, "SByte") //(String a, String b)

		    if (boolean13 == False)
                goto INSN_184529E70
            endif
		    return "sbyte"

		    INSN_184529E1B:

		    if (constant107 != 0x2879E23D)
                goto INSN_184529E4B
            endif

		    System.Boolean boolean14 = System.String.Equals(typeName, "Char") //(String a, String b)

		    if (boolean14 == False)
                goto INSN_184529E70
            endif
		    return "char"

		    INSN_184529E4B:

		    if (constant112 != 0x298E5E84)
                goto INSN_184529E70
            endif

		    System.Boolean boolean15 = System.String.Equals(typeName, "Int64") //(String a, String b)

		    if (boolean15 != False)
                goto INSN_184529E73
            endif
		endif
        

		INSN_184529E73:
		return typeName



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeHelper
	static System.String GetNiceName(System.Type type)

		System.String name = type.Name

		System.String niceName = ProjectM.CodeGeneration.CodeHelper.GetNiceName(name) //(String typeName)
		return niceName
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeHelper
	static System.String GetSuffix(System.String typeName)

		if (typeName != 0)

		    System.Boolean boolean = System.String.Equals(typeName, "Decimal") //(String a, String b)

		    if (boolean != False)
		        return "m"
		    endif
            

		    System.Boolean boolean2 = System.String.Equals(typeName, "Double") //(String a, String b)

		    if (boolean2 == False)
                goto INSN_18452A208
            endif
		    return "d"

		    INSN_18452A208:

		    System.Boolean boolean3 = System.String.Equals(typeName, "Single") //(String a, String b)

		    if (boolean3 == False)
                goto INSN_18452A22B
            endif
		    return "f"

		    INSN_18452A22B:

		    System.Boolean boolean4 = System.String.Equals(typeName, "UInt32") //(String a, String b)

		    if (boolean4 == False)
                goto INSN_18452A24E
            endif
		    return "u"

		    INSN_18452A24E:

		    System.Boolean boolean5 = System.String.Equals(typeName, "Int64") //(String a, String b)

		    if (boolean5 == False)
                goto INSN_18452A271
            endif
		    return "l"

		    INSN_18452A271:

		    System.Boolean boolean6 = System.String.Equals(typeName, "UInt64") //(String a, String b)

		    if (boolean6 != False)
                goto INSN_18452A295
            endif
		endif
        

		INSN_18452A295:
		return ""



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeHelper
	static System.String GetSuffix(System.Type type)

		System.String name = type.Name

		if (name != 0)

		    System.Boolean boolean = System.String.Equals(name, "Decimal") //(String a, String b)

		    if (boolean != False)
		        return "m"
		    endif
            

		    System.Boolean boolean2 = System.String.Equals(name, "Double") //(String a, String b)

		    if (boolean2 == False)
                goto INSN_18452A061
            endif
		    return "d"

		    INSN_18452A061:

		    System.Boolean boolean3 = System.String.Equals(name, "Single") //(String a, String b)

		    if (boolean3 == False)
                goto INSN_18452A084
            endif
		    return "f"

		    INSN_18452A084:

		    System.Boolean boolean4 = System.String.Equals(name, "UInt32") //(String a, String b)

		    if (boolean4 == False)
                goto INSN_18452A0A7
            endif
		    return "u"

		    INSN_18452A0A7:

		    System.Boolean boolean5 = System.String.Equals(name, "Int64") //(String a, String b)

		    if (boolean5 == False)
                goto INSN_18452A0CA
            endif
		    return "l"

		    INSN_18452A0CA:

		    System.Boolean boolean6 = System.String.Equals(name, "UInt64") //(String a, String b)

		    if (boolean6 == False)
		    endif
            
		    return ""
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeHelper
	static System.Void .cctor()
		. = "
        "


