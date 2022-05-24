Type: ScriptReference_Editor


	Generated Pseudocode:

	Declaring Type: ProjectM.ScriptReference_Editor
	ProjectM.ScriptMethodReference Convert()
		System.Char[] local1 = new System.Char[1]
		local1[0] = 46

		System.String[] stringArray = .Split(local1) //(Char[] separator)
		System.Int32 length = stringArray.Length
		System.Int32 local5 = length - 1
		System.String string = stringArray[local5]

		length..ctor()

		length..ctor(string) //(String source)
		this.MethodName = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ScriptReference_Editor
	static System.Boolean IsCompatible(System.Type expectedFunctionType, System.Reflection.MethodInfo methodInfo)

		System.Reflection.MethodInfo method = expectedFunctionType.GetMethod("Invoke") //(String name)

		System.Reflection.ParameterInfo[] parameters = method.GetParameters()
		System.Func`2<System.Reflection.ParameterInfo,System.Type> <>9__3_0 = ProjectM.ScriptReference_Editor/<>c.<>9__3_0

		if (<>9__3_0 == 0)
		    ProjectM.ScriptReference_Editor/<>c <>c = ProjectM.ScriptReference_Editor/<>c.<>9
		    System.Func`2<System.Reflection.ParameterInfo,System.Type> func = new System.Func`2<System.Reflection.ParameterInfo,System.Type>()

		    func..ctor(<>c, {'<IsCompatible>b__3_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.ScriptReference_Editor/<>c.<>9 = func
		endif
        

		System.Collections.Generic.IEnumerable`1<System.Reflection.ParameterInfo> iEnumerable = System.Linq.Enumerable.Select<System.Reflection.ParameterInfo, System.Type>(parameters, <>9__3_0) //(IEnumerable`1 source, Func`2 selector)

		System.Reflection.ParameterInfo[] parameters2 = methodInfo.GetParameters()
		System.Func`2<System.Reflection.ParameterInfo,System.Type> <>9__3_1 = ProjectM.ScriptReference_Editor/<>c.<>9__3_1

		if (<>9__3_1 != 0)
            goto INSN_182EDE2AF
        endif
		ProjectM.ScriptReference_Editor/<>c <>c2 = ProjectM.ScriptReference_Editor/<>c.<>9
		System.Func`2<System.Reflection.ParameterInfo,System.Type> func2 = new System.Func`2<System.Reflection.ParameterInfo,System.Type>()

		func2..ctor(<>c2, {'<IsCompatible>b__3_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		ProjectM.ScriptReference_Editor/<>c.<>9 = func2

		INSN_182EDE2AF:

		System.Collections.Generic.IEnumerable`1<System.Reflection.ParameterInfo> iEnumerable2 = System.Linq.Enumerable.Select<System.Reflection.ParameterInfo, System.Type>(parameters2, func2) //(IEnumerable`1 source, Func`2 selector)

		System.Boolean boolean = System.Linq.Enumerable.SequenceEqual<System.Type>(iEnumerable, iEnumerable2) //(IEnumerable`1 first, IEnumerable`1 second)

		System.Type returnType = method.ReturnType

		System.Type returnType2 = methodInfo.ReturnType

		System.Boolean boolean2 = returnType.Equals(returnType2) //(Object obj)
		return boolean2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ScriptReference_Editor
	static System.Void ContentTest(UnityEngine.Component c, ProjectM.ScriptReference_Editor scriptReference, System.Type delegateType, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)



	Generated Pseudocode:

	Declaring Type: ProjectM.ScriptReference_Editor
	static System.String GetTypeName(System.Type type)

		System.Type underlyingType = System.Nullable.GetUnderlyingType(type) //(Type nullableType)
		ulong local4 = 0

		System.Boolean boolean = System.Type.op_Inequality(underlyingType, local4) //(Type left, Type right)

		if (boolean == False)

		    System.String name = type.Name
		    System.Char[] local7 = new System.Char[1]
		    local7[0] = 38

		    System.String string = name.TrimEnd(local7) //(Char[] trimChars)

		    System.Boolean isGenericType = type.IsGenericType

		    if (isGenericType != False)

		        System.String name2 = type.Name

		        System.Int32 int32 = name2.IndexOf({'96' (constant value of type System.Char)}) //(Char value)
		        ulong local15 = 0

		        System.String string2 = string.Substring(local15, int32) //(Int32 startIndex, Int32 length)
		        System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		        stringBuilder..ctor(string2) //(String value)

		        System.Text.StringBuilder stringBuilder2 = stringBuilder.Append({'60' (constant value of type System.Char)}) //(Char value)

		        System.Type[] genericArguments = type.GetGenericArguments()
		        ulong local22 = 0
		        System.Int32 length = genericArguments.Length

		        if (local22 < length)
		            System.Type type = genericArguments[local22]

		            if (1 == 0)

		                System.Text.StringBuilder stringBuilder3 = stringBuilder.Append({'44' (constant value of type System.Char)}) //(Char value)
		            endif
                    

		            System.String typeName = ProjectM.ScriptReference_Editor.GetTypeName(type) //(Type type)

		            System.Text.StringBuilder stringBuilder4 = stringBuilder.Append(typeName) //(String value)
		            local22 += 1
		        endif
                

		        System.Text.StringBuilder stringBuilder5 = stringBuilder.Append({'62' (constant value of type System.Char)}) //(Char value)

		        System.String string3 = stringBuilder.ToString()
		        return string3
		    endif
            

		    System.Boolean isArray = type.IsArray

		    if (isArray != False)
                goto INSN_182EDDFCD
            endif

		    if (string == 0)
                goto INSN_182EDDFC5
            endif

		    [instruction error - managed method being called is null]

		    if (isArray <= True)
                goto INSN_182EDDEE5
            endif

		    if (isArray <= True)
                goto INSN_182EDDE5A
            endif

		    if (isArray != True)
                goto INSN_182EDDDFC
            endif

		    System.Boolean boolean2 = System.String.Equals(string, "Void") //(String a, String b)

		    if (boolean2 == False)
                goto INSN_182EDDFC5
            endif

		    INSN_182EDDDFC:

		    if ("void" != 0xD2EC146C)
                goto INSN_182EDDE29
            endif

		    System.Boolean boolean3 = System.String.Equals(string, "UInt32") //(String a, String b)

		    if (boolean3 == False)
                goto INSN_182EDDFC5
            endif

		    INSN_182EDDE29:

		    if ("uint" != 0xE58E64DA)
                goto INSN_182EDDFC5
            endif

		    System.Boolean boolean4 = System.String.Equals(string, "Object") //(String a, String b)

		    if (boolean4 == False)
                goto INSN_182EDDFC5
            endif

		    INSN_182EDDE5A:

		    if ("object" != 0x8E464C28)
                goto INSN_182EDDE87
            endif

		    System.Boolean boolean5 = System.String.Equals(string, "Double") //(String a, String b)

		    if (boolean5 == False)
                goto INSN_182EDDFC5
            endif

		    INSN_182EDDE87:

		    if ("double" != 0xA19A545F)
                goto INSN_182EDDEB4
            endif

		    System.Boolean boolean6 = System.String.Equals(string, "Int32") //(String a, String b)

		    if (boolean6 == False)
                goto INSN_182EDDFC5
            endif

		    INSN_182EDDEB4:

		    if ("int" != 0xA5AAF4EC)
                goto INSN_182EDDFC5
            endif

		    System.Boolean boolean7 = System.String.Equals(string, "Decimal") //(String a, String b)

		    if (boolean7 == False)
                goto INSN_182EDDFC5
            endif

		    INSN_182EDDEE5:

		    if ("decimal" <= 0x2D9FADF1)
                goto INSN_182EDDF73
            endif

		    if ("decimal" != 0x4EE6C772)
                goto INSN_182EDDF1D
            endif

		    System.Boolean boolean8 = System.String.Equals(string, "UInt16") //(String a, String b)

		    if (boolean8 == False)
                goto INSN_182EDDFC5
            endif

		    INSN_182EDDF1D:

		    if ("ushort" != 0x4EF81093)
                goto INSN_182EDDF4A
            endif

		    System.Boolean boolean9 = System.String.Equals(string, "UInt64") //(String a, String b)

		    if (boolean9 == False)
                goto INSN_182EDDFC5
            endif

		    INSN_182EDDF4A:

		    if ("ulong" != 0x604F4858)
                goto INSN_182EDDFC5
            endif

		    System.Boolean boolean10 = System.String.Equals(string, "String") //(String a, String b)

		    if (boolean10 == False)
                goto INSN_182EDDFC5
            endif

		    INSN_182EDDF73:

		    if ("string" != 0x298E5E84)
                goto INSN_182EDDF9C
            endif

		    System.Boolean boolean11 = System.String.Equals(string, "Int64") //(String a, String b)

		    if (boolean11 == False)
                goto INSN_182EDDFC5
            endif

		    INSN_182EDDF9C:

		    if ("long" != 0x2D9FADF1)
                goto INSN_182EDDFC5
            endif

		    System.Boolean boolean12 = System.String.Equals(string, "Int16") //(String a, String b)

		    if (boolean12 == False)
                goto INSN_182EDDFC5
            endif

		    INSN_182EDDFC5:

		    INSN_182EDDFCD:

		    System.Type elementType = type.GetElementType()

		    System.String typeName2 = ProjectM.ScriptReference_Editor.GetTypeName(elementType) //(Type type)

		    System.String string4 = System.String.Concat(typeName2, "[]") //(String str0, String str1)
		endif
        

		System.String typeName3 = ProjectM.ScriptReference_Editor.GetTypeName(underlyingType) //(Type type)

		System.String string5 = System.String.Concat(typeName3, "?") //(String str0, String str1)
		return string5
		throw new System.IndexOutOfRangeException()


