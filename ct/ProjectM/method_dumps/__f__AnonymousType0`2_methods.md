Type: <>f__AnonymousType0`2


	Generated Pseudocode:

	Declaring Type: <>f__AnonymousType0`2
	<Id>j__TPar get_Id()
		<Id>j__TPar <Id>i__Field = this.<Id>i__Field
		return <Id>i__Field



	Generated Pseudocode:

	Declaring Type: <>f__AnonymousType0`2
	<Count>j__TPar get_Count()
		<Count>j__TPar <Count>i__Field = this.<Count>i__Field
		return <Count>i__Field



	Generated Pseudocode:

	Declaring Type: <>f__AnonymousType0`2
	System.Void .ctor(<Id>j__TPar Id, <Count>j__TPar Count)

		base..ctor()
		this.<Id>i__Field = Id
		this.<Count>i__Field = Count
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: <>f__AnonymousType0`2
	System.Boolean Equals(System.Object value)

		if (constant1 != 0)

		    System.Collections.Generic.EqualityComparer`1<<Id>j__TPar> default = System.Collections.Generic.EqualityComparer`1<<Id>j__TPar>.get_Default()
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Boolean boolean = default.Equals()

		    if (boolean != False)

		        System.Collections.Generic.EqualityComparer`1<<Count>j__TPar> default2 = System.Collections.Generic.EqualityComparer`1<<Count>j__TPar>.get_Default()
		        //UNKNOWN CLASS OFFSET READ HERE

		        System.Boolean boolean2 = default2.Equals()
		    else
		        ulong local8 = 0
		    endif
            
		    return local8
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: <>f__AnonymousType0`2
	System.Int32 GetHashCode()

		System.Collections.Generic.EqualityComparer`1<<Id>j__TPar> default = System.Collections.Generic.EqualityComparer`1<<Id>j__TPar>.get_Default()
		<Id>j__TPar <Id>i__Field = this.<Id>i__Field

		System.Int32 hashCode = default.GetHashCode(<Id>i__Field) //(T obj)

		System.Collections.Generic.EqualityComparer`1<<Count>j__TPar> default2 = System.Collections.Generic.EqualityComparer`1<<Count>j__TPar>.get_Default()
		<Count>j__TPar <Count>i__Field = this.<Count>i__Field

		System.Int32 hashCode2 = default2.GetHashCode(<Count>i__Field) //(T obj)
		System.Int64 local7 = 0xA8A0062
		System.Int64 local8 = hashCode * 0x5AAAAAD7
		local7 -= local8
		hashCode2 += local7
		return hashCode2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: <>f__AnonymousType0`2
	System.String ToString()
		ulong local1 = 0
		System.Int32 2 = 2
		System.Object[] local2 = new System.Object[0]
		<Id>j__TPar <Id>i__Field = this.<Id>i__Field

		if (<Id>i__Field != 0)

		    System.String string = <Id>i__Field.ToString()
		endif
        

		if (local1 == 0)
            goto INSN_1832A89D1
        endif

		if (local2 == 0)
            goto INSN_1832A8A59
        endif

		INSN_1832A89D1:
		local2[0] = local1
		<Count>j__TPar <Count>i__Field = this.<Count>i__Field

		System.String string2 = .ToString()

		if (string2 == 0)
            goto INSN_1832A8A19
        endif

		if (string2 == 0)
            goto INSN_1832A8A79
        endif

		INSN_1832A8A19:
		local2[1] = string2
		ulong local9 = 0

		System.String string3 = System.String.Format(local9, "{{ Id = {0}, Count = {1} }}", local2) //(IFormatProvider provider, String format, Object[] args)
		return string3
		throw new System.NullReferenceException()

		INSN_1832A8A59:

		INSN_1832A8A79:


