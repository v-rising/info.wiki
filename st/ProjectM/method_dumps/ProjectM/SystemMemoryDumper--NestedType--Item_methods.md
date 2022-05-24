Type: Item


	Generated Pseudocode:

	Declaring Type: ProjectM.SystemMemoryDumper/Item
	System.Void .ctor(System.Reflection.FieldInfo rootField, System.Int32 size, System.String info)

		base..ctor()
		this._RootField = rootField
		this._Info = info
		this.Size = size

		System.String name = rootField.Name
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor(name) //(String value)
		this._PathBuilder = stringBuilder
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemMemoryDumper/Item
	System.Void .ctor(System.Reflection.FieldInfo rootField, System.Int32 size)

		base..ctor()
		this._RootField = rootField
		this._Info = ""
		this.Size = size

		System.String name = rootField.Name
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor(name) //(String value)
		this._PathBuilder = stringBuilder
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemMemoryDumper/Item
	System.Void AddToPath(System.String s)
		System.Text.StringBuilder _PathBuilder = this._PathBuilder

		System.String string = System.String.Concat(s, ".") //(String str0, String str1)
		ulong local6 = 0

		System.Text.StringBuilder stringBuilder = _PathBuilder.Insert(local6, string) //(Int32 index, String value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemMemoryDumper/Item
	System.String ToString()
		ulong local2 = 0
		ulong local3 = 0
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()
		System.Int32 size = this.Size

		System.String string = System.String.Format("[{0} byte", size) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder2 = stringBuilder.Append(string) //(String value)
		System.Int32 size2 = this.Size

		if (size2 > 0x186A0)
		    System.Single local12 = local2 * 9.536743E-07

		    System.String string2 = .ToString("0.00") //(String format)

		    System.String string3 = System.String.Concat(" (", string2, " mb)") //(String str0, String str1, String str2)

		    System.Text.StringBuilder stringBuilder3 = stringBuilder.Append(string3) //(String value)
		endif
        
		System.Reflection.FieldInfo _RootField = this._RootField

		System.Type fieldType = _RootField.FieldType

		System.String name = fieldType.Name
		System.Int64 local22 = 1
		System.Char[] local23 = new System.Char[1]
		System.Int64 local24 = 96
		local23[0] = local24

		System.String[] stringArray = name.Split(local23) //(Char[] separator)
		System.String local28 = stringArray[0]

		System.String string4 = System.String.Concat("] ", local28, "<") //(String str0, String str1, String str2)

		System.Text.StringBuilder stringBuilder4 = stringBuilder.Append(string4) //(String value)
		System.Reflection.FieldInfo _RootField2 = this._RootField

		System.Type fieldType2 = _RootField2.FieldType

		System.Type[] genericArguments = fieldType2.GetGenericArguments()
		System.Int32 length = genericArguments.Length

		System.Collections.Generic.IEnumerable`1<System.Type> iEnumerable = System.Linq.Enumerable.Take<System.Type>(genericArguments, length) //(IEnumerable`1 source, Int32 count)

		if (local3 >= local37)
            goto INSN_1847C82BB
        endif
		local3 += local3

		if (local3 == local37)
            goto INSN_1847C83C3
        endif
		local3 += 1

		INSN_1847C82BB:
		  = local3.

		if (local3 < local39)
		    local3 += local3
		    local3 += 1
		endif
        
		  = local3.

		if (local3 == 0)
            goto INSN_1847C840E
        endif

		if (local3 >= local41)
            goto INSN_1847C8387
        endif
		local3 += local3

		if (local3 == local41)
            goto INSN_1847C83F7
        endif
		local3 += 1

		INSN_1847C8387:
		  = local3.

		System.String string5 = System.String.Format("{0}, ", local3) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder5 = stringBuilder.Append(string5) //(String value)
		endwhile
    
		goto INSN_1847C86C7
    
		string5 += string5
		stringBuilder5 += constant63
		string5 += string5
		stringBuilder5 += constant63

		INSN_1847C83F7:
		string5 += string5
		stringBuilder5 += constant63

		INSN_1847C840E:
		ulong local48 = 0

		if (local3 == 0)
        goto INSN_1847C848D
    endif

		if (local48 >= local49)
        goto INSN_1847C8476
    endif
		local48 += local48
		local48 += 1

		INSN_1847C8476:
		  = local48.

		INSN_1847C848D:

		if (local47 != 0)
        goto INSN_1847C86CD
    endif
		local3 += local3
		local48 += 312
		local48 += constant69

		if (genericArguments.Length == 0)
        goto INSN_1847C84F7
    endif

		System.Type type = System.Linq.Enumerable.Last<System.Type>(genericArguments) //(IEnumerable`1 source)

		System.String string6 = System.String.Format("{0}>", type) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder6 = stringBuilder.Append(string6) //(String value)

		INSN_1847C84F7:
		System.Int64 local56 = 5
		System.String[] local57 = new System.String[5]

		System.String string7 = stringBuilder.ToString()

		if (string7 == 0)
        goto INSN_1847C8551
    endif

		if (string7 == 0)
        goto INSN_1847C86D8
    endif

		INSN_1847C8551:
		local57[0] = string7

		if (" " == 0)
        goto INSN_1847C8595
    endif

		if (" " == 0)
        goto INSN_1847C86FE
    endif

		INSN_1847C8595:
		local57[1] = " "

		if (" " == 0)
        goto INSN_1847C85EB
    endif

		if (" " == 0)
        goto INSN_1847C871E
    endif

		INSN_1847C85EB:
		local57[2] = " "

		if (": " == 0)
        goto INSN_1847C862F
    endif

		if (": " == 0)
        goto INSN_1847C873E
    endif

		INSN_1847C862F:
		local57[3] = ": "

		if (" " == 0)
        goto INSN_1847C8669
    endif

		if (": " == 0)
        goto INSN_1847C875E
    endif

		INSN_1847C8669:
		local57[4] = " "

		System.String string8 = System.String.Concat(local57) //(String[] values)
		return string8
		throw new System.NullReferenceException()

		INSN_1847C86CD:

		INSN_1847C86D8:

		INSN_1847C86FE:

		INSN_1847C871E:

		INSN_1847C873E:

		INSN_1847C875E:


