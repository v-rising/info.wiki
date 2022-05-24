Type: LayerMaskExtensions


	Generated Pseudocode:

	Declaring Type: RootMotion.LayerMaskExtensions
	static System.Boolean Contains(UnityEngine.LayerMask mask, System.Int32 layer)
		System.Int32 local2 = mask.m_Mask

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Boolean local5 =  == 
		return local5



	Generated Pseudocode:

	Declaring Type: RootMotion.LayerMaskExtensions
	static UnityEngine.LayerMask Create(System.String[] layerNames)

		UnityEngine.LayerMask layerMask = RootMotion.LayerMaskExtensions.NamesToMask(layerNames) //(String[] layerNames)
		return layerMask



	Generated Pseudocode:

	Declaring Type: RootMotion.LayerMaskExtensions
	static UnityEngine.LayerMask Create(System.Int32[] layerNumbers)
		ulong local2 = 0

		System.Int32 int32 = UnityEngine.LayerMask.op_Implicit(local2) //(LayerMask mask)
		ulong local4 = 0
		System.Int32 length = layerNumbers.Length

		if (local4 < length)
		    System.Int32 int322 = layerNumbers[local4]

		    UnityEngine.LayerMask layerMask = UnityEngine.LayerMask.op_Implicit(int32) //(Int32 intVal)
		    System.Int32 local10 = layerMask.m_Mask

		    UnityEngine.LayerMask layerMask2 = UnityEngine.LayerMask.op_Implicit(local10) //(Int32 intVal)
		    local4 += 1
		endif
        
		return int32
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.LayerMaskExtensions
	static UnityEngine.LayerMask NamesToMask(System.String[] layerNames)
		ulong local2 = 0

		System.Int32 int32 = UnityEngine.LayerMask.op_Implicit(local2) //(LayerMask mask)
		ulong local4 = 0
		System.Int32 length = layerNames.Length

		if (local4 < length)
		    System.String string = layerNames[local4]

		    UnityEngine.LayerMask layerMask = UnityEngine.LayerMask.op_Implicit(int32) //(Int32 intVal)
		    System.Int32 local10 = layerMask.m_Mask

		    System.Int32 int322 = UnityEngine.LayerMask.NameToLayer(string) //(String layerName)

		    UnityEngine.LayerMask layerMask2 = UnityEngine.LayerMask.op_Implicit(local10) //(Int32 intVal)
		    local4 += 1
		endif
        
		return int32
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.LayerMaskExtensions
	static UnityEngine.LayerMask LayerNumbersToMask(System.Int32[] layerNumbers)
		ulong local2 = 0

		System.Int32 int32 = UnityEngine.LayerMask.op_Implicit(local2) //(LayerMask mask)
		ulong local4 = 0
		System.Int32 length = layerNumbers.Length

		if (local4 < length)
		    System.Int32 int322 = layerNumbers[local4]

		    UnityEngine.LayerMask layerMask = UnityEngine.LayerMask.op_Implicit(int32) //(Int32 intVal)
		    System.Int32 local10 = layerMask.m_Mask

		    UnityEngine.LayerMask layerMask2 = UnityEngine.LayerMask.op_Implicit(local10) //(Int32 intVal)
		    local4 += 1
		endif
        
		return int32
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.LayerMaskExtensions
	static UnityEngine.LayerMask Inverse(UnityEngine.LayerMask original)

		System.Int32 int32 = UnityEngine.LayerMask.op_Implicit(original) //(LayerMask mask)

		UnityEngine.LayerMask layerMask = UnityEngine.LayerMask.op_Implicit(int32) //(Int32 intVal)
		return layerMask



	Generated Pseudocode:

	Declaring Type: RootMotion.LayerMaskExtensions
	static UnityEngine.LayerMask AddToMask(UnityEngine.LayerMask original, System.String[] layerNames)

		[instruction error - managed method being called is null]

		UnityEngine.LayerMask layerMask = RootMotion.LayerMaskExtensions.NamesToMask(layerNames) //(String[] layerNames)
		System.Int32 local6 = layerMask.m_Mask

		[instruction error - managed method being called is null]
		System.Int32 local8 = layerMask.m_Mask

		[instruction error - managed method being called is null]
		return layerMask



	Generated Pseudocode:

	Declaring Type: RootMotion.LayerMaskExtensions
	static UnityEngine.LayerMask RemoveFromMask(UnityEngine.LayerMask original, System.String[] layerNames)

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		UnityEngine.LayerMask layerMask = RootMotion.LayerMaskExtensions.NamesToMask(layerNames) //(String[] layerNames)
		System.Int32 local8 = layerMask.m_Mask

		[instruction error - managed method being called is null]
		System.Int32 local10 = layerMask.m_Mask

		[instruction error - managed method being called is null]
		return layerMask



	Generated Pseudocode:

	Declaring Type: RootMotion.LayerMaskExtensions
	static System.String[] MaskToNames(UnityEngine.LayerMask original)
		System.Int32 local1 = original.m_Mask
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		ulong local3 = 0

		UnityEngine.LayerMask layerMask = UnityEngine.LayerMask.op_Implicit(local1) //(Int32 intVal)

		if (layerMask == 1)

		    System.String string = UnityEngine.LayerMask.LayerToName(local3) //(Int32 layer)

		    System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(string) //(String value)

		    if (isNullOrEmpty == False)

		        list.Add(string) //(T item)
		    endif
            
		    local3 += 1

		    System.String[] stringArray = list.ToArray()
		    return stringArray
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.LayerMaskExtensions
	static System.Int32[] MaskToNumbers(UnityEngine.LayerMask original)
		System.Int32 local1 = original.m_Mask
		System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		list..ctor()
		ulong local3 = 0

		UnityEngine.LayerMask layerMask = UnityEngine.LayerMask.op_Implicit(local1) //(Int32 intVal)

		if (layerMask == 1)

		    list.Add(local3) //(T item)
		endif
        
		local3 += 1

		System.Int32[] int32Array = list.ToArray()
		return int32Array
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.LayerMaskExtensions
	static System.String MaskToString(UnityEngine.LayerMask original)
		System.Int32 local1 = original.m_Mask
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		ulong local3 = 0

		UnityEngine.LayerMask layerMask = UnityEngine.LayerMask.op_Implicit(local1) //(Int32 intVal)

		if (layerMask == 1)

		    System.String string = UnityEngine.LayerMask.LayerToName(local3) //(Int32 layer)

		    System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(string) //(String value)

		    if (isNullOrEmpty == False)

		        list.Add(string) //(T item)
		    endif
            
		    local3 += 1

		    System.String[] stringArray = list.ToArray()

		    System.String string2 = System.String.Join(", ", stringArray) //(String separator, String[] value)
		    return string2
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.LayerMaskExtensions
	static System.String MaskToString(UnityEngine.LayerMask original, System.String delimiter)
		System.Int32 local2 = original.m_Mask
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		ulong local4 = 0

		[instruction error - managed method being called is null]

		if (list == 1)

		    System.String string = UnityEngine.LayerMask.LayerToName(local4) //(Int32 layer)

		    [instruction error - managed method being called is null]

		    if (string == 0)

		        list.Add(string) //(T item)
		    endif
            
		    local4 += 1

		    System.String[] stringArray = list.ToArray()

		    System.String string2 = System.String.Join(delimiter, stringArray) //(String separator, String[] value)
		    return string2
		    throw new System.NullReferenceException()


