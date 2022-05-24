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
            goto INSN_181D0293B
        endif
		local3 += local3

		if (local3 == local37)
            goto INSN_181D02A43
        endif
		local3 += 1

		INSN_181D0293B:
		  = local3.

		if (local3 < local39)
		    local3 += local3
		    local3 += 1
		endif
        
		  = local3.

		if (local3 == 0)
            goto INSN_181D02A8E
        endif

		if (local3 >= local41)
            goto INSN_181D02A07
        endif
		local3 += local3

		if (local3 == local41)
            goto INSN_181D02A77
        endif
		local3 += 1

		INSN_181D02A07:
		  = local3.

		System.String string5 = System.String.Format("{0}, ", local3) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder5 = stringBuilder.Append(string5) //(String value)
		endwhile
    
		goto INSN_181D02D47
    
		string5 += string5
		stringBuilder5 += constant63
		string5 += string5
		stringBuilder5 += constant63

		INSN_181D02A77:
		string5 += string5
		stringBuilder5 += constant63

		INSN_181D02A8E:
		ulong local48 = 0

		if (local3 == 0)
        goto INSN_181D02B0D
    endif

		if (local48 >= local49)
        goto INSN_181D02AF6
    endif
		local48 += local48
		local48 += 1

		INSN_181D02AF6:
		  = local48.

		INSN_181D02B0D:

		if (local47 != 0)
        goto INSN_181D02D4D
    endif
		local3 += local3
		local48 += 312
		local48 += constant69

		if (genericArguments.Length == 0)
        goto INSN_181D02B77
    endif

		System.Type type = System.Linq.Enumerable.Last<System.Type>(genericArguments) //(IEnumerable`1 source)

		System.String string6 = System.String.Format("{0}>", type) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder6 = stringBuilder.Append(string6) //(String value)

		INSN_181D02B77:
		System.Int64 local56 = 5
		System.String[] local57 = new System.String[5]

		System.String string7 = stringBuilder.ToString()

		if (string7 == 0)
        goto INSN_181D02BD1
    endif

		if (string7 == 0)
        goto INSN_181D02D58
    endif

		INSN_181D02BD1:
		local57[0] = string7

		if (" " == 0)
        goto INSN_181D02C15
    endif

		if (" " == 0)
        goto INSN_181D02D7E
    endif

		INSN_181D02C15:
		local57[1] = " "

		if (" " == 0)
        goto INSN_181D02C6B
    endif

		if (" " == 0)
        goto INSN_181D02D9E
    endif

		INSN_181D02C6B:
		local57[2] = " "

		if (": " == 0)
        goto INSN_181D02CAF
    endif

		if (": " == 0)
        goto INSN_181D02DBE
    endif

		INSN_181D02CAF:
		local57[3] = ": "

		if (" " == 0)
        goto INSN_181D02CE9
    endif

		if (": " == 0)
        goto INSN_181D02DDE
    endif

		INSN_181D02CE9:
		local57[4] = " "

		System.String string8 = System.String.Concat(local57) //(String[] values)
		return string8
		throw new System.NullReferenceException()

		INSN_181D02D4D:

		INSN_181D02D58:

		INSN_181D02D7E:

		INSN_181D02D9E:

		INSN_181D02DBE:

		INSN_181D02DDE:


