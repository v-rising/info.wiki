Type: AssetGuid


	Generated Pseudocode:

	Declaring Type: ProjectM.AssetGuid
	System.Boolean get_IsEmpty()

		if (constant1 == 0)

		    if (this._b == 0)

		        if (this._c == 0)
		            System.Boolean local1 = this._d == 0
		            return local1
		        endif
                
		        ulong local2 = 0
		        return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.AssetGuid
	static ProjectM.AssetGuid get_Empty()
		ulong local0 = 0
		il2cppMethodInfo. = local0
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: ProjectM.AssetGuid
	static ProjectM.AssetGuid NewGuid()
		ulong local0 = 0

		System.Guid guid = System.Guid.NewGuid()

		System.Byte[] byteArray = .ToByteArray()

		ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromBytes()
		il2cppMethodInfo. = constant12
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: ProjectM.AssetGuid
	System.Void .ctor(System.Int32 a, System.Int32 b, System.Int32 c, System.Int32 d)
		this._d = 0
		this._a = a
		this._b = b
		this._c = c
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AssetGuid
	static ProjectM.AssetGuid FromGuid(System.Guid guid)

		System.Byte[] byteArray = il2cppMethodInfo.ToByteArray()

		ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromBytes()
		guid._a = constant2
		return guid



	Generated Pseudocode:

	Declaring Type: ProjectM.AssetGuid
	System.Byte[] ToByteArray()
		ulong local1 = 0

		System.Guid guid = .ToGuid()

		System.Byte[] byteArray = .ToByteArray()
		return byteArray



	Generated Pseudocode:

	Declaring Type: ProjectM.AssetGuid
	static ProjectM.AssetGuid FromBytes(System.Byte[] b)
		b.m_value = b
		return b
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AssetGuid
	System.Int32 GetResult(System.UInt32 me, System.UInt32 them)
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.AssetGuid
	System.Boolean Equals(ProjectM.AssetGuid g)

		if (constant1 == constant2)

		    if (constant3 == this._b)

		        if (constant3 == this._c)

		            if (constant3 == this._d)
		                return True
		            endif
                    
		            ulong local2 = 0
		            return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.AssetGuid
	static System.Boolean op_Equality(ProjectM.AssetGuid a, ProjectM.AssetGuid b)

		if (constant1 == constant2)

		    if (constant3 == a._b)

		        if (constant3 == a._c)
		            System.Boolean local2 = constant3 == a._d
		            return local2
		        endif
                
		        ulong local3 = 0
		        return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.AssetGuid
	static System.Boolean op_Inequality(ProjectM.AssetGuid a, ProjectM.AssetGuid b)

		if (constant2 == a)

		    if (constant3 == a)

		        if (constant3 == constant5)
		            System.Boolean local3 = constant3 != constant5
		            return local3
		        endif
                
		        return True



	Generated Pseudocode:

	Declaring Type: ProjectM.AssetGuid
	System.Boolean Equals(System.Object o)

		if (o != 0)

		    if (o != 0)
		        local3 = o

		        if (local3 == constant10)
		            local4 = o

		            if (local4 == this._b)
		                local5 = o

		                if (constant9 == this._c)
		                    local6 = o
		                    System.Boolean local7 = constant9 == this._d
		                    return local7
		                endif
                        
		                ulong local8 = 0
		                return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.AssetGuid
	System.Int32 GetHashCode()
		ulong local1 = 0

		System.Guid guid = .ToGuid()

		System.Int32 hashCode = .GetHashCode()
		return hashCode



	Generated Pseudocode:

	Declaring Type: ProjectM.AssetGuid
	System.Guid ToGuid()
		ulong local2 = 0
		this._a = local2
		this._c = local2

		[instruction error - managed method being called is null]
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.AssetGuid
	System.Int32 CompareTo(ProjectM.AssetGuid value)

		if (constant2 == constant1)
		    System.Int32 int32 = this._b

		    if (constant3 == int32)
		        System.Int32 int322 = this._c

		        if (constant3 == int322)
		            System.Int32 int323 = this._d

		            if (constant3 == int323)
		                ulong local5 = 0
		                return local5
		            endif
                    
		        else
		            return 1
		        endif
                
		    endif
            
		    return 1
		endif
        
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.AssetGuid
	static System.Boolean ValidString(System.String hexString)

		if (hexString != 0)

		    if (hexString.m_stringLength == 32)
		        ulong local1 = 0

		        if (local1 < hexString.m_stringLength)

		            System.Char chars = hexString.Chars

		            if (hexString > 5)

		                if (hexString > 5)

		                    System.Boolean isDigit = System.Char.IsDigit(chars) //(Char c)

		                    if (isDigit == False)
                                goto INSN_18455FD5C
                            endif
		                endif
                        
		                local1 += 1
		            endif
                    
		            return True
		        endif
                
		        ulong local6 = 0
		        return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.AssetGuid
	static ProjectM.AssetGuid FromString(System.String hexString)

		System.Boolean boolean = il2cppMethodInfo.Contains("-") //(String value)

		if (boolean != False)

		    System.String string = il2cppMethodInfo.Replace("-", "") //(String oldValue, String newValue)
		endif
        

		System.Int32 int32 = ProjectM.AssetGuid.ReadIntFromHex()
		System.Int32 8 = 8

		System.Int32 int322 = ProjectM.AssetGuid.ReadIntFromHex()
		System.Int32 16 = 16

		System.Int32 int323 = ProjectM.AssetGuid.ReadIntFromHex()
		System.Int32 24 = 24

		System.Int32 int324 = ProjectM.AssetGuid.ReadIntFromHex()
		hexString. = int32
		return hexString
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AssetGuid
	static System.Int32 ReadIntFromHex(System.String hexString, System.Int32 index)

		System.Byte byte = ProjectM.AssetGuid.ReadByteFromHex(hexString, index) //(String hexString, Int32 index)

		System.Char chars = hexString.Chars
		System.Int64 local6 = 87

		if (chars < constant2)
		else
		endif
        
		chars -= local6

		System.Char chars2 = hexString.Chars

		if (chars2 >= constant4)
            goto INSN_18455F825
        endif

		INSN_18455F825:
		chars2 -= local6

		System.Char chars3 = hexString.Chars
		chars = chars3

		if (chars3 >= constant6)
            goto INSN_18455F855
        endif

		INSN_18455F855:
		chars -= local6

		System.Char chars4 = hexString.Chars

		if (chars4 >= constant8)
            goto INSN_18455F87B
        endif

		INSN_18455F87B:
		chars4 -= local6

		System.Char chars5 = hexString.Chars
		chars = chars5

		if (chars5 >= constant10)
            goto INSN_18455F8A9
        endif

		INSN_18455F8A9:
		chars -= local6

		System.Char chars6 = hexString.Chars

		if (chars6 >= constant12)
            goto INSN_18455F8CD
        endif
		System.Int64 local22 = 48

		INSN_18455F8CD:
		chars6 -= local22
		chars6 = chars
		chars4 = chars2
		return chars6
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AssetGuid
	static System.Byte ReadByteFromHex(System.String hexString, System.Int32 index)

		System.Char chars = hexString.Chars
		System.Int64 local4 = 87

		if (chars < constant2)
		else
		endif
        
		System.Int32 local6 = index + 1
		chars -= local4

		System.Char chars2 = hexString.Chars

		if (chars2 >= constant4)
            goto INSN_18455F771
        endif
		System.Int64 local9 = 48

		INSN_18455F771:
		chars2 -= local9
		return chars2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AssetGuid
	static System.Byte CharToHexValue(System.Char charVal)

		if (charVal < constant1)
		    System.Int64 local1 = 48
		    charVal -= local1
		    return charVal
		endif
        
		System.Int64 local3 = 55
		charVal -= local3
		return charVal



	Generated Pseudocode:

	Declaring Type: ProjectM.AssetGuid
	static System.Boolean TryParse(System.String text, ProjectM.AssetGuid& value)

		if (text != 0)

		    if (text.m_stringLength == 32)
		        ulong local2 = 0

		        if (local2 < text.m_stringLength)

		            System.Char chars = text.Chars

		            if (text > 5)

		                if (text > 5)

		                    System.Boolean isDigit = System.Char.IsDigit(chars) //(Char c)

		                    if (isDigit == False)
                                goto INSN_18455FC86
                            endif
		                endif
                        
		                local2 += 1
		            endif
                    

		            System.Boolean boolean = text.Contains("-") //(String value)

		            if (boolean == False)
                        goto INSN_18455FC38
                    endif

		            System.String string = text.Replace("-", "") //(String oldValue, String newValue)

		            INSN_18455FC38:
		            ulong local12 = 0

		            System.Int32 int32 = ProjectM.AssetGuid.ReadIntFromHex(string, local12) //(String hexString, Int32 index)
		            System.Int32 8 = 8

		            System.Int32 int322 = ProjectM.AssetGuid.ReadIntFromHex(string, 8) //(String hexString, Int32 index)
		            System.Int32 16 = 16

		            System.Int32 int323 = ProjectM.AssetGuid.ReadIntFromHex(string, 16) //(String hexString, Int32 index)
		            System.Int32 24 = 24

		            System.Int32 int324 = ProjectM.AssetGuid.ReadIntFromHex(string, 24) //(String hexString, Int32 index)
		        else
		            ulong local20 = 0
		        endif
                
		        value._a = local20
		        return local20



	Generated Pseudocode:

	Declaring Type: ProjectM.AssetGuid
	System.String ToString()
		System.Char[] local1 = new System.Char[32]

		ProjectM.AssetGuid.WriteIntegerHexChars()
		System.Int32 int32 = this._b
		System.Int32 8 = 8

		ProjectM.AssetGuid.WriteIntegerHexChars(int32, local1, 8) //(Int32 value, Char[] characters, Int32 index)
		System.Int32 int322 = this._c
		System.Int32 16 = 16

		ProjectM.AssetGuid.WriteIntegerHexChars(int322, local1, 16) //(Int32 value, Char[] characters, Int32 index)
		System.Int32 int323 = this._d
		System.Int32 24 = 24

		ProjectM.AssetGuid.WriteIntegerHexChars(int323, local1, 24) //(Int32 value, Char[] characters, Int32 index)
		ulong local11 = 0

		System.String string = local11.CreateString(local1) //(Char[] val)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.AssetGuid
	static System.Void WriteIntegerHexChars(System.Int32 value, System.Char[] characters, System.Int32 index)

		ProjectM.AssetGuid.WriteByteChars(value, characters, index) //(Byte data, Char[] characters, Int32 index)
		System.Int64 local5 = 48
		local5 += value
		characters[0] = local5
		local5 += value
		characters[0] = local5
		local5 += value
		characters[0] = local5
		local5 += value
		characters[0] = local5
		local5 += value
		characters[0] = local5
		index += 7
		local5 += value
		characters[0] = local5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AssetGuid
	static System.Void WriteByteChars(System.Byte data, System.Char[] characters, System.Int32 index)
		System.Int64 local4 = 48
		local4 += data
		characters[0] = local4
		index += 1
		local4 += data
		characters[0] = local4
		return
		throw new System.NullReferenceException()


