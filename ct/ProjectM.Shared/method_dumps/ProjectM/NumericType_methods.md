Type: NumericType


	Generated Pseudocode:

	Declaring Type: ProjectM.NumericType
	System.Void .ctor(System.Object obj)

		base..ctor()

		System.Boolean isNumbericType = ProjectM.TypeUtilities.IsNumbericType(obj) //(Object obj)
		this.value = obj

		System.Type type = obj.GetType()
		this.type = type
		ProjectM.Exceptions.NumericTypeExpectedException numericTypeExpectedException = new ProjectM.Exceptions.NumericTypeExpectedException()

		numericTypeExpectedException..ctor("The type of object in the NumericType constructor must be numeric.") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.NumericType
	System.Object GetValue()
		System.Object value = this.value
		return value



	Generated Pseudocode:

	Declaring Type: ProjectM.NumericType
	System.Void SetValue(System.Object newValue)
		this.value = newValue



	Generated Pseudocode:

	Declaring Type: ProjectM.NumericType
	System.Boolean Equals(ProjectM.NumericType other)

		System.Boolean boolean = ProjectM.NumericType.op_GreaterThan(this, other) //(NumericType left, NumericType right)

		if (boolean != False)
		    ulong local4 = 0
		    return local4
		endif
        

		System.Boolean boolean2 = ProjectM.NumericType.op_LessThan(this, other) //(NumericType left, NumericType right)
		System.Boolean local7 = boolean2 == False
		return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.NumericType
	System.Boolean Equals(System.Object obj)

		if (obj != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (obj != 0)

		        System.ComponentModel.IContainer container = base.Container
		        return container
		    endif
            
		    System.Boolean local5 = this.value == obj
		    return local5
		endif
        
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.NumericType
	System.Int32 GetHashCode()
		System.Object value = this.value

		[instruction error - managed method being called is null]
		return constant2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.NumericType
	System.String ToString()
		System.Object value = this.value

		[instruction error - managed method being called is null]
		return constant2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.NumericType
	static System.Boolean op_LessThan(ProjectM.NumericType left, ProjectM.NumericType right)
		System.Object value = left.value
		System.Object value2 = right.value
		System.Type type = left.type
		ulong local5 = 0

		System.TypeCode typeCode = System.Type.GetTypeCode(type) //(Type type)

		if (typeCode <= 10)
		    local5 += constant23
		    local7 = value2
		    System.Boolean local8 = "{il2cpp field on {'constant28' (constant value of type Cpp2IL.Core.Analysis.ResultModels.LocalPointer)}, offset 0x0}" < local7
		    return local8

		    if ( == local8)
		        local9 = value2
		        return constant43

		        if ( != constant43)
                    goto INSN_183870B3C
                endif
		        local10 = value2
		        System.Boolean local11 = "{il2cpp field on {'constant43' (constant value of type Cpp2IL.Core.Analysis.ResultModels.LocalPointer)}, offset 0x0}" < local10
		        return local11

		        if ( != local11)
                    goto INSN_183870B4B
                endif
		        local12 = value2
		        return constant63

		        if ( != constant63)
                    goto INSN_183870B5A
                endif
		        local13 = value2
		        System.Boolean local14 = "{il2cpp field on {'constant63' (constant value of type Cpp2IL.Core.Analysis.ResultModels.LocalPointer)}, offset 0x0}" < local13
		        return local14

		        if ( != local14)
                    goto INSN_183870B69
                endif
		        local15 = value2
		        return constant83

		        if ( != constant83)
                    goto INSN_183870B78
                endif
		        local16 = value2
		        System.Boolean local17 = "{il2cpp field on {'constant83' (constant value of type Cpp2IL.Core.Analysis.ResultModels.LocalPointer)}, offset 0x0}" < local16
		        return local17

		        if ( != local17)
                    goto INSN_183870B87
                endif
		        local18 = value2
		        return constant103

		        if ( != constant103)
                    goto INSN_183870B96
                endif
		        local19 = value2
		        return constant113

		        if ( != constant113)
                    goto INSN_183870BA5
                endif
		        return constant123
		        local20 = value2

		        if ( != constant135)
                    goto INSN_183870BAB
                endif
		        local22 = value2

		        System.Boolean boolean = System.Decimal.op_LessThan()
		        return boolean
		        throw new System.NullReferenceException()
		    endif
            

		    INSN_183870B3C:

		    INSN_183870B4B:

		    INSN_183870B5A:

		    INSN_183870B69:

		    INSN_183870B78:

		    INSN_183870B87:

		    INSN_183870B96:

		    INSN_183870BA5:

		    INSN_183870BAB:



	Generated Pseudocode:

	Declaring Type: ProjectM.NumericType
	static System.Boolean op_GreaterThan(ProjectM.NumericType left, ProjectM.NumericType right)
		System.Object value = left.value
		System.Object value2 = right.value
		System.Type type = left.type
		ulong local5 = 0

		System.TypeCode typeCode = System.Type.GetTypeCode(type) //(Type type)

		if (typeCode <= 10)
		    local5 += constant23
		    local7 = value2
		    System.Boolean local8 = "{il2cpp field on {'constant28' (constant value of type Cpp2IL.Core.Analysis.ResultModels.LocalPointer)}, offset 0x0}" > local7
		    return local8

		    if ( == local8)
		        local9 = value2
		        return constant43

		        if ( != constant43)
                    goto INSN_18387035C
                endif
		        local10 = value2
		        System.Boolean local11 = "{il2cpp field on {'constant43' (constant value of type Cpp2IL.Core.Analysis.ResultModels.LocalPointer)}, offset 0x0}" > local10
		        return local11

		        if ( != local11)
                    goto INSN_18387036B
                endif
		        local12 = value2
		        return constant63

		        if ( != constant63)
                    goto INSN_18387037A
                endif
		        local13 = value2
		        System.Boolean local14 = "{il2cpp field on {'constant63' (constant value of type Cpp2IL.Core.Analysis.ResultModels.LocalPointer)}, offset 0x0}" > local13
		        return local14

		        if ( != local14)
                    goto INSN_183870389
                endif
		        local15 = value2
		        return constant83

		        if ( != constant83)
                    goto INSN_183870398
                endif
		        local16 = value2
		        System.Boolean local17 = "{il2cpp field on {'constant83' (constant value of type Cpp2IL.Core.Analysis.ResultModels.LocalPointer)}, offset 0x0}" > local16
		        return local17

		        if ( != local17)
                    goto INSN_1838703A7
                endif
		        local18 = value2
		        return constant103

		        if ( != constant103)
                    goto INSN_1838703B6
                endif
		        local19 = value2
		        return constant113

		        if ( != constant113)
                    goto INSN_1838703C5
                endif
		        return constant123
		        local20 = value2

		        if ( != constant135)
                    goto INSN_1838703CB
                endif
		        local22 = value2

		        System.Boolean boolean = System.Decimal.op_GreaterThan()
		        return boolean
		        throw new System.NullReferenceException()
		    endif
            

		    INSN_18387035C:

		    INSN_18387036B:

		    INSN_18387037A:

		    INSN_183870389:

		    INSN_183870398:

		    INSN_1838703A7:

		    INSN_1838703B6:

		    INSN_1838703C5:

		    INSN_1838703CB:



	Generated Pseudocode:

	Declaring Type: ProjectM.NumericType
	static System.Boolean op_Equality(ProjectM.NumericType left, ProjectM.NumericType right)

		System.Boolean boolean = ProjectM.NumericType.op_GreaterThan(left, right) //(NumericType left, NumericType right)

		if (boolean != False)
		    ulong local4 = 0
		    return local4
		endif
        

		System.Boolean boolean2 = ProjectM.NumericType.op_LessThan(left, right) //(NumericType left, NumericType right)
		System.Boolean local7 = boolean2 == False
		return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.NumericType
	static System.Boolean op_Inequality(ProjectM.NumericType left, ProjectM.NumericType right)

		System.Boolean boolean = ProjectM.NumericType.op_GreaterThan(left, right) //(NumericType left, NumericType right)

		if (boolean == False)
		    return True
		endif
        

		System.Boolean boolean2 = ProjectM.NumericType.op_LessThan(left, right) //(NumericType left, NumericType right)
		System.Boolean local6 = boolean2 == False
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.NumericType
	static System.Boolean op_LessThanOrEqual(ProjectM.NumericType left, ProjectM.NumericType right)

		System.Boolean boolean = ProjectM.NumericType.op_GreaterThan(left, right) //(NumericType left, NumericType right)

		if (boolean == False)

		    System.Boolean boolean2 = ProjectM.NumericType.op_LessThan(left, right) //(NumericType left, NumericType right)

		    if (boolean2 == False)
		        return True
		    endif
            

		    System.Boolean boolean3 = ProjectM.NumericType.op_LessThan(left, right) //(NumericType left, NumericType right)
		    return boolean3



	Generated Pseudocode:

	Declaring Type: ProjectM.NumericType
	static System.Boolean op_GreaterThanOrEqual(ProjectM.NumericType left, ProjectM.NumericType right)

		System.Boolean boolean = ProjectM.NumericType.op_GreaterThan(left, right) //(NumericType left, NumericType right)

		if (boolean == False)

		    System.Boolean boolean2 = ProjectM.NumericType.op_LessThan(left, right) //(NumericType left, NumericType right)

		    if (boolean2 == False)
		        return True
		    endif
            

		    System.Boolean boolean3 = ProjectM.NumericType.op_GreaterThan(left, right) //(NumericType left, NumericType right)
		    return boolean3


