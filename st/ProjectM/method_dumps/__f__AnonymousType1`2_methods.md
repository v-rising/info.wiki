Type: <>f__AnonymousType1`2


	Generated Pseudocode:

	Declaring Type: <>f__AnonymousType1`2
	<skin>j__TPar get_skin()
		<skin>j__TPar <skin>i__Field = this.<skin>i__Field
		return <skin>i__Field



	Generated Pseudocode:

	Declaring Type: <>f__AnonymousType1`2
	<prefabGuidComponent>j__TPar get_prefabGuidComponent()
		<prefabGuidComponent>j__TPar <prefabGuidComponent>i__Field = this.<prefabGuidComponent>i__Field
		return <prefabGuidComponent>i__Field



	Generated Pseudocode:

	Declaring Type: <>f__AnonymousType1`2
	System.Void .ctor(<skin>j__TPar skin, <prefabGuidComponent>j__TPar prefabGuidComponent)

		base..ctor()
		this.<skin>i__Field = skin
		this.<prefabGuidComponent>i__Field = prefabGuidComponent
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: <>f__AnonymousType1`2
	System.Boolean Equals(System.Object value)

		if (constant1 != 0)

		    System.Collections.Generic.EqualityComparer`1<<skin>j__TPar> default = System.Collections.Generic.EqualityComparer`1<<skin>j__TPar>.get_Default()
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Boolean boolean = default.Equals()

		    if (boolean != False)

		        System.Collections.Generic.EqualityComparer`1<<prefabGuidComponent>j__TPar> default2 = System.Collections.Generic.EqualityComparer`1<<prefabGuidComponent>j__TPar>.get_Default()
		        //UNKNOWN CLASS OFFSET READ HERE

		        System.Boolean boolean2 = default2.Equals()
		    else
		        ulong local8 = 0
		    endif
            
		    return local8
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: <>f__AnonymousType1`2
	System.Int32 GetHashCode()

		System.Collections.Generic.EqualityComparer`1<<skin>j__TPar> default = System.Collections.Generic.EqualityComparer`1<<skin>j__TPar>.get_Default()
		<skin>j__TPar <skin>i__Field = this.<skin>i__Field

		System.Int32 hashCode = default.GetHashCode(<skin>i__Field) //(T obj)

		System.Collections.Generic.EqualityComparer`1<<prefabGuidComponent>j__TPar> default2 = System.Collections.Generic.EqualityComparer`1<<prefabGuidComponent>j__TPar>.get_Default()
		<prefabGuidComponent>j__TPar <prefabGuidComponent>i__Field = this.<prefabGuidComponent>i__Field

		System.Int32 hashCode2 = default2.GetHashCode(<prefabGuidComponent>i__Field) //(T obj)
		System.Int64 local7 = 0xD7C5CCBB
		System.Int64 local8 = hashCode * 0x5AAAAAD7
		local7 -= local8
		hashCode2 += local7
		return hashCode2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: <>f__AnonymousType1`2
	System.String ToString()
		System.Object[] local1 = new System.Object[2]
		<skin>j__TPar <skin>i__Field = this.<skin>i__Field
		ulong local3 = 0

		if (<skin>i__Field != 0)

		    System.String string = <skin>i__Field.ToString()
		else
		endif
        

		if (local3 == 0)
            goto INSN_1817ED9DA
        endif

		if (local1 == 0)
            goto INSN_1817EDA6C
        endif

		INSN_1817ED9DA:
		local1[0] = local3
		<prefabGuidComponent>j__TPar <prefabGuidComponent>i__Field = this.<prefabGuidComponent>i__Field

		if (<prefabGuidComponent>i__Field == 0)
            goto INSN_1817EDA27
        endif

		System.String string2 = <prefabGuidComponent>i__Field.ToString()

		if (string2 == 0)
            goto INSN_1817EDA27
        endif

		if (string2 == 0)
            goto INSN_1817EDA8C
        endif

		INSN_1817EDA27:
		local1[1] = string2
		ulong local8 = 0

		System.String string3 = System.String.Format(local8, "{{ skin = {0}, prefabGuidComponent = {1} }}", local1) //(IFormatProvider provider, String format, Object[] args)
		return string3
		throw new System.NullReferenceException()

		INSN_1817EDA6C:

		INSN_1817EDA8C:


