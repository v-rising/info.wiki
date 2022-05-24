Type: StringParsing


	Generated Pseudocode:

	Declaring Type: Engine.Console.StringParsing
	static System.Void RegisterParseableType(Engine.Console.StringParsing/TryParseDelegate`1<T> tryParseDelegate)

		if ( == 1)
		endif
        
		System.Type type = new System.Type()
		type._impl = tryParseDelegate

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Type' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		  = .
		Engine.Console.StringParsing/TryParseDelegate tryParseDelegate = new Engine.Console.StringParsing/TryParseDelegate()

		tryParseDelegate..ctor(type, null) //(Object object, IntPtr method)

		tryParseDelegate.set_Item(typeFromHandle, tryParseDelegate) //(TKey key, TValue value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.StringParsing
	static System.Void RegisterParseableDecimalType(Engine.Console.StringParsing/TryParseNumberDelegate`1<T> tryParseDelegate, System.Globalization.NumberStyles style)
		System.Int32 local2 = style.value__

		if ( == 1)
		endif
        
		System.Type type = new System.Type()
		type._impl = tryParseDelegate
		type. = local2

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Type' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		  = .
		Engine.Console.StringParsing/TryParseDelegate tryParseDelegate = new Engine.Console.StringParsing/TryParseDelegate()

		tryParseDelegate..ctor()

		tryParseDelegate.set_Item(typeFromHandle, tryParseDelegate) //(TKey key, TValue value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.StringParsing
	static System.Boolean TryParse(System.String s, T& value)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Type' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean boolean = Engine.Console.StringParsing.TryParse(typeFromHandle, s, local2) //(Type t, String s, Object& value)

		if (boolean == False)
		    ulong local7 = 0
		    value. = local7
		    return local7
		endif
        
		  = boolean.

		if ("{il2cpp array field il2cppMethodInfo->}" != 1)
            goto INSN_1833EA2DC
        endif

		INSN_1833EA2DC:
		local8 = local2
		value. = local8
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.StringParsing
	static System.Boolean TryParse(System.Type t, System.String s, System.Object& value)
		  = .

		System.Boolean boolean = .TryGetValue()

		if (boolean == False)
		    ulong local6 = 0
		    return local6
		endif
        

		[instruction error - managed method being called is null]
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.StringParsing
	static System.Boolean IsParseableType(System.Type type)
		  = .

		System.Boolean boolean = .ContainsKey(type) //(TKey key)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.StringParsing
	static System.Boolean IsParseableType()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		System.Boolean isParseableType = Engine.Console.StringParsing.IsParseableType(typeFromHandle) //(Type type)
		return isParseableType



	Generated Pseudocode:

	Declaring Type: Engine.Console.StringParsing
	static System.Void .cctor()
		System.Collections.Generic.Dictionary`2<System.Type,Engine.Console.StringParsing/TryParseDelegate> dictionary = new System.Collections.Generic.Dictionary`2<System.Type,Engine.Console.StringParsing/TryParseDelegate>()

		dictionary..ctor()
		. = dictionary
		Engine.Console.StringParsing/TryParseDelegate`1<System.String> tryParseDelegate = new Engine.Console.StringParsing/TryParseDelegate`1<System.String>()
		ulong local2 = 0

		tryParseDelegate..ctor(local2, {'TryParseString' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.StringParsing.RegisterParseableType<System.String>(tryParseDelegate) //(TryParseDelegate`1 tryParseDelegate)
		Engine.Console.StringParsing/TryParseDelegate`1<System.Boolean> tryParseDelegate2 = new Engine.Console.StringParsing/TryParseDelegate`1<System.Boolean>()
		ulong local4 = 0

		tryParseDelegate2..ctor(local4, {'TryParseBool' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.StringParsing.RegisterParseableType<System.Boolean>(tryParseDelegate2) //(TryParseDelegate`1 tryParseDelegate)
		Engine.Console.StringParsing/TryParseDelegate`1<System.Char> tryParseDelegate3 = new Engine.Console.StringParsing/TryParseDelegate`1<System.Char>()
		ulong local6 = 0

		tryParseDelegate3..ctor(local6, {'TryParse' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.StringParsing.RegisterParseableType<System.Char>(tryParseDelegate3) //(TryParseDelegate`1 tryParseDelegate)
		Engine.Console.StringParsing/TryParseDelegate`1<System.Byte> tryParseDelegate4 = new Engine.Console.StringParsing/TryParseDelegate`1<System.Byte>()
		ulong local8 = 0

		tryParseDelegate4..ctor(local8, {'TryParse' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.StringParsing.RegisterParseableType<System.Byte>(tryParseDelegate4) //(TryParseDelegate`1 tryParseDelegate)
		Engine.Console.StringParsing/TryParseDelegate`1<System.SByte> tryParseDelegate5 = new Engine.Console.StringParsing/TryParseDelegate`1<System.SByte>()
		ulong local10 = 0

		tryParseDelegate5..ctor(local10, {'TryParse' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.StringParsing.RegisterParseableType<System.SByte>(tryParseDelegate5) //(TryParseDelegate`1 tryParseDelegate)
		Engine.Console.StringParsing/TryParseDelegate`1<System.Int16> tryParseDelegate6 = new Engine.Console.StringParsing/TryParseDelegate`1<System.Int16>()
		ulong local12 = 0

		tryParseDelegate6..ctor(local12, {'TryParse' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.StringParsing.RegisterParseableType<System.Int16>(tryParseDelegate6) //(TryParseDelegate`1 tryParseDelegate)
		Engine.Console.StringParsing/TryParseDelegate`1<System.Int32> tryParseDelegate7 = new Engine.Console.StringParsing/TryParseDelegate`1<System.Int32>()
		ulong local14 = 0

		tryParseDelegate7..ctor(local14, {'TryParse' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.StringParsing.RegisterParseableType<System.Int32>(tryParseDelegate7) //(TryParseDelegate`1 tryParseDelegate)
		Engine.Console.StringParsing/TryParseDelegate`1<System.Int64> tryParseDelegate8 = new Engine.Console.StringParsing/TryParseDelegate`1<System.Int64>()
		ulong local16 = 0

		tryParseDelegate8..ctor(local16, {'TryParse' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.StringParsing.RegisterParseableType<System.Int64>(tryParseDelegate8) //(TryParseDelegate`1 tryParseDelegate)
		Engine.Console.StringParsing/TryParseDelegate`1<System.UInt16> tryParseDelegate9 = new Engine.Console.StringParsing/TryParseDelegate`1<System.UInt16>()
		ulong local18 = 0

		tryParseDelegate9..ctor(local18, {'TryParse' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.StringParsing.RegisterParseableType<System.UInt16>(tryParseDelegate9) //(TryParseDelegate`1 tryParseDelegate)
		Engine.Console.StringParsing/TryParseDelegate`1<System.UInt32> tryParseDelegate10 = new Engine.Console.StringParsing/TryParseDelegate`1<System.UInt32>()
		ulong local20 = 0

		tryParseDelegate10..ctor(local20, {'TryParse' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.StringParsing.RegisterParseableType<System.UInt32>(tryParseDelegate10) //(TryParseDelegate`1 tryParseDelegate)
		Engine.Console.StringParsing/TryParseDelegate`1<System.UInt64> tryParseDelegate11 = new Engine.Console.StringParsing/TryParseDelegate`1<System.UInt64>()
		ulong local22 = 0

		tryParseDelegate11..ctor(local22, {'TryParse' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.StringParsing.RegisterParseableType<System.UInt64>(tryParseDelegate11) //(TryParseDelegate`1 tryParseDelegate)
		Engine.Console.StringParsing/TryParseNumberDelegate`1<System.Double> tryParseNumberDelegate = new Engine.Console.StringParsing/TryParseNumberDelegate`1<System.Double>()
		ulong local24 = 0

		tryParseNumberDelegate..ctor(local24, {'TryParse' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.StringParsing.RegisterParseableDecimalType<System.Double>(tryParseNumberDelegate, 231) //(TryParseNumberDelegate`1 tryParseDelegate, NumberStyles style)
		Engine.Console.StringParsing/TryParseNumberDelegate`1<System.Single> tryParseNumberDelegate2 = new Engine.Console.StringParsing/TryParseNumberDelegate`1<System.Single>()
		ulong local26 = 0

		tryParseNumberDelegate2..ctor(local26, {'TryParse' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.StringParsing.RegisterParseableDecimalType<System.Single>(tryParseNumberDelegate2, 167) //(TryParseNumberDelegate`1 tryParseDelegate, NumberStyles style)
		Engine.Console.StringParsing/TryParseNumberDelegate`1<System.Decimal> tryParseNumberDelegate3 = new Engine.Console.StringParsing/TryParseNumberDelegate`1<System.Decimal>()
		ulong local28 = 0

		tryParseNumberDelegate3..ctor(local28, {'TryParse' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.StringParsing.RegisterParseableDecimalType<System.Decimal>(tryParseNumberDelegate3, 111) //(TryParseNumberDelegate`1 tryParseDelegate, NumberStyles style)
		Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.Byte>> tryParseDelegate12 = new Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.Byte>>()

		tryParseDelegate12..ctor()

		Engine.Console.StringParsing.RegisterParseableType<System.Nullable`1<System.Byte>>(tryParseDelegate12) //(TryParseDelegate`1 tryParseDelegate)
		Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.Char>> tryParseDelegate13 = new Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.Char>>()

		tryParseDelegate13..ctor()

		Engine.Console.StringParsing.RegisterParseableType<System.Nullable`1<System.Char>>(tryParseDelegate13) //(TryParseDelegate`1 tryParseDelegate)
		Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.SByte>> tryParseDelegate14 = new Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.SByte>>()

		tryParseDelegate14..ctor()

		Engine.Console.StringParsing.RegisterParseableType<System.Nullable`1<System.SByte>>(tryParseDelegate14) //(TryParseDelegate`1 tryParseDelegate)
		Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.Int16>> tryParseDelegate15 = new Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.Int16>>()

		tryParseDelegate15..ctor()

		Engine.Console.StringParsing.RegisterParseableType<System.Nullable`1<System.Int16>>(tryParseDelegate15) //(TryParseDelegate`1 tryParseDelegate)
		Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.Int32>> tryParseDelegate16 = new Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.Int32>>()

		tryParseDelegate16..ctor()

		Engine.Console.StringParsing.RegisterParseableType<System.Nullable`1<System.Int32>>(tryParseDelegate16) //(TryParseDelegate`1 tryParseDelegate)
		Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.Int64>> tryParseDelegate17 = new Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.Int64>>()

		tryParseDelegate17..ctor()

		Engine.Console.StringParsing.RegisterParseableType<System.Nullable`1<System.Int64>>(tryParseDelegate17) //(TryParseDelegate`1 tryParseDelegate)
		Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.UInt16>> tryParseDelegate18 = new Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.UInt16>>()

		tryParseDelegate18..ctor()

		Engine.Console.StringParsing.RegisterParseableType<System.Nullable`1<System.UInt16>>(tryParseDelegate18) //(TryParseDelegate`1 tryParseDelegate)
		Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.UInt32>> tryParseDelegate19 = new Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.UInt32>>()

		tryParseDelegate19..ctor()

		Engine.Console.StringParsing.RegisterParseableType<System.Nullable`1<System.UInt32>>(tryParseDelegate19) //(TryParseDelegate`1 tryParseDelegate)
		Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.UInt64>> tryParseDelegate20 = new Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.UInt64>>()

		tryParseDelegate20..ctor()

		Engine.Console.StringParsing.RegisterParseableType<System.Nullable`1<System.UInt64>>(tryParseDelegate20) //(TryParseDelegate`1 tryParseDelegate)
		Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.Double>> tryParseDelegate21 = new Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.Double>>()

		tryParseDelegate21..ctor()

		Engine.Console.StringParsing.RegisterParseableType<System.Nullable`1<System.Double>>(tryParseDelegate21) //(TryParseDelegate`1 tryParseDelegate)
		Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.Single>> tryParseDelegate22 = new Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.Single>>()

		tryParseDelegate22..ctor()

		Engine.Console.StringParsing.RegisterParseableType<System.Nullable`1<System.Single>>(tryParseDelegate22) //(TryParseDelegate`1 tryParseDelegate)
		Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.Decimal>> tryParseDelegate23 = new Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.Decimal>>()

		tryParseDelegate23..ctor()

		Engine.Console.StringParsing.RegisterParseableType<System.Nullable`1<System.Decimal>>(tryParseDelegate23) //(TryParseDelegate`1 tryParseDelegate)
		Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.Boolean>> tryParseDelegate24 = new Engine.Console.StringParsing/TryParseDelegate`1<System.Nullable`1<System.Boolean>>()

		tryParseDelegate24..ctor()

		Engine.Console.StringParsing.RegisterParseableType<System.Nullable`1<System.Boolean>>(tryParseDelegate24) //(TryParseDelegate`1 tryParseDelegate)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.StringParsing
	static System.Boolean TryParseNullable(System.String value, System.Nullable`1<T>& result)

		[instruction error - managed method being called is null]

		if (StringParsing == 0)

		    if (StringParsing != 0)
		        ulong local4 = 0

		        [instruction error - managed method being called is null]
		    else
		        ulong local5 = 0
		        result.value = local5
		        return local5
		    endif
            
		    ulong local6 = 0
		endif
        
		result.value = local6
		return True



	Generated Pseudocode:

	Declaring Type: Engine.Console.StringParsing
	static System.Boolean TryParseString(System.String s, System.String& value)
		value. = s
		return True



	Generated Pseudocode:

	Declaring Type: Engine.Console.StringParsing
	static System.Boolean TryParseBool(System.String s, System.Boolean& value)

		System.Boolean boolean = System.String.Equals(s, "1") //(String a, String b)

		if (boolean == False)

		    System.Boolean boolean2 = System.String.Equals(s, "0") //(String a, String b)

		    if (boolean2 == False)

		        System.Boolean boolean3 = System.Boolean.TryParse(s, value) //(String value, Boolean& result)
		        return boolean3
		    endif
            
		    return True
		endif
        
		return True


