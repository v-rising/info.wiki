Type: SequenceDebugUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Debugging.SequenceDebugUtility
	static System.String GetPrintableSequenceState(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)
		ulong local2 = 0

		Stunlock.Sequencer.SequenceAsset componentData = .GetComponentData<Stunlock.Sequencer.SequenceAsset>(entity) //(Entity entity)

		Stunlock.Sequencer.SequenceDebugInfo componentData2 = .GetComponentData<Stunlock.Sequencer.SequenceDebugInfo>(entity) //(Entity entity)
		  = componentData2.
		  = componentData2.
		  = componentData2.
		  = componentData2.
		System.Byte byte0014 = componentData2.CreatorName.bytes.offset0032.byte0014

		Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.EventStateElement> buffer = .GetBuffer<Stunlock.Sequencer.EventStateElement>(entity) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement> buffer2 = .GetBuffer<Stunlock.Sequencer.BlackboardElement>(entity) //(Entity entity)

		..ctor()
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()

		System.String string = System.String.Format("Asset: {0} Creator: {1}", stringBuilder, stringBuilder) //(String format, Object arg0, Object arg1)

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(string) //(String value)

		ProjectM.Sequencer.Debugging.SequenceDebugUtility.AppendBlackboardData()

		Stunlock.Sequencer.SequenceBlob value = stringBuilder.Value

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		ProjectM.Sequencer.Debugging.SequenceDebugUtility.AppendStateRecursive()

		System.String string2 = stringBuilder.ToString()
		return string2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Debugging.SequenceDebugUtility
	static System.Void AppendStateRecursive(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, Stunlock.Sequencer.SequenceBlob& sequenceBlob, Unity.Collections.NativeArray`1<Stunlock.Sequencer.EventStateElement> eventStates, Stunlock.Sequencer.Blackboard blackboard, System.Int32 nodeIndex, System.Int32 indentation, System.Text.StringBuilder sb)

		Stunlock.Sequencer.NodeMetaData item = .Item
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		Stunlock.Sequencer.NodeMetaData item2 = .Item

		if (constant35 != 0)

		    if (constant35 == 5)

		        ProjectM.Sequencer.ParticleEvent item3 = .Item

		        Stunlock.Sequencer.SequenceAssetReferences componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<Stunlock.Sequencer.SequenceAssetReferences>(entityManager, entity) //(EntityManager manager, Entity entity)
		        System.Int32 prefabAssetIndex = item3.PrefabAssetIndex
		        System.Collections.Generic.List`1<UnityEngine.Object> objects = componentData.Objects
		        ulong local15 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = objects._items
		        T t = _items[prefabAssetIndex]

		        System.String name = t.name

		        System.String string = local20.ToString()
		        local23 = local20

		        System.String string2 = System.String.Concat(string, " (", "Null", "))") //(String str0, String str1, String str2, String str3)
		    else

		        Stunlock.Sequencer.NodeMetaData item4 = .Item
		        System.Int32 index = item4.Index

		        Stunlock.Sequencer.FlowEventBlob item5 = .Item
		        System.Int64 local28 = 4
		        System.Object[] local29 = new System.Object[4]

		        System.String string3 = local30.ToString()
		        local32 = local30

		        if (string3 != 0)

		            if (constant62 == 0)
                        goto INSN_182E6EB0F
                    endif
		        endif
                
		        local29[0] = string3
		        Stunlock.Sequencer.FlowTypeEnum flowType = item5.FlowType

		        if (flowType == constant70)
                    goto INSN_182E6E493
                endif

		        if (flowType == constant72)
                    goto INSN_182E6EB2F
                endif

		        INSN_182E6E493:
		        local29[1] = flowType
		        System.UInt16 childStartIndex = item5.ChildStartIndex

		        if (childStartIndex == constant76)
                    goto INSN_182E6E4E5
                endif

		        if (childStartIndex == constant78)
                    goto INSN_182E6EB4F
                endif

		        INSN_182E6E4E5:
		        local29[2] = childStartIndex
		        System.UInt16 childCount = item5.ChildCount
		        childStartIndex = childCount

		        if (childCount == constant82)
                    goto INSN_182E6E537
                endif

		        if (childCount == constant84)
                    goto INSN_182E6EB6F
                endif

		        INSN_182E6E537:
		        local29[3] = childStartIndex

		        System.String string4 = System.String.Format("{0}({1}) ({2}-{3})", local29) //(String format, Object[] args)
		    endif
            
		endif
        
		ulong local38 = 0

		if ( <= 0)
            goto INSN_182E6E596
        endif

		System.Text.StringBuilder stringBuilder = sequenceBlob.Append("  ") //(String value)
		local38 += 1
		endwhile
    
		goto INSN_182E6EB09
    

		System.Single single = sequenceBlob.Read<System.Single>(local38) //(Blackboard blackboard)
		ulong local42 = 0

		System.Globalization.CultureInfo invariantCulture = System.Globalization.CultureInfo.InvariantCulture

		System.String string5 = local42.ToString(invariantCulture) //(IFormatProvider provider)
		System.Int64 local46 = 5
		System.Object[] local47 = new System.Object[5]

		if (item2 == 0)
        goto INSN_182E6E63D
    endif

		if (local47 == 0)
        goto INSN_182E6EB8F
    endif

		INSN_182E6E63D:
		local47[0] = item2

		if (local47 == 0)
        goto INSN_182E6E690
    endif

		if (local47 == 0)
        goto INSN_182E6EBAF
    endif

		INSN_182E6E690:
		local47[1] = local47

		if (local47 == 0)
        goto INSN_182E6E6E7
    endif

		if (local47 == 0)
        goto INSN_182E6EBCF
    endif

		INSN_182E6E6E7:
		local47[2] = local47

		if (local47 == 0)
        goto INSN_182E6E73E
    endif

		if (local47 == 0)
        goto INSN_182E6EBEF
    endif

		INSN_182E6E73E:
		local47[3] = local47

		if (local47 == 0)
        goto INSN_182E6E780
    endif

		if (local47 == 0)
        goto INSN_182E6EC0F
    endif

		INSN_182E6E780:
		local47[4] = local47

		System.String string6 = System.String.Format("{0} - Status: {1} - PlaybackSpeed: {2} - time: {3} duration: {4}", local47) //(String format, Object[] args)
		System.Int64 local50 = 4
		  = new [4]

		if (local47 == 0)
        goto INSN_182E6E7EF
    endif

		if (string6 == 0)
        goto INSN_182E6EC35
    endif

		INSN_182E6E7EF:
		local47. = local47

		if (string6 == 0)
        goto INSN_182E6E842
    endif

		if (string6 == 0)
        goto INSN_182E6EC55
    endif

		INSN_182E6E842:
		string6. = string6

		if (string6 == 0)
        goto INSN_182E6E899
    endif

		if (string6 == 0)
        goto INSN_182E6EC75
    endif

		INSN_182E6E899:
		string6. = string6

		if (string6 == 0)
        goto INSN_182E6E8F0
    endif

		if (string6 == 0)
        goto INSN_182E6EC95
    endif

		INSN_182E6E8F0:
		string6. = string6

		System.String string7 = System.String.Format()

		System.Text.StringBuilder stringBuilder2 = sequenceBlob.AppendLine(string7) //(String value)

		if (stringBuilder2 != 5)
        goto INSN_182E6EA5A
    endif

		ProjectM.Sequencer.ParticleEvent item6 = .Item

		if (string6 <= 0)
        goto INSN_182E6E98C
    endif

		System.Text.StringBuilder stringBuilder3 = sequenceBlob.Append("  ") //(String value)

		if (string6 != 0)
        goto INSN_182E6E970
    endif

		INSN_182E6E98C:

		Unity.Mathematics.float3 float3 = sequenceBlob.Read<Unity.Mathematics.float3>()

		System.String string8 = System.String.Concat()

		System.Text.StringBuilder stringBuilder4 = sequenceBlob.AppendLine(string8) //(String value)

		if (string6 <= 0)
        goto INSN_182E6EA08
    endif

		System.Text.StringBuilder stringBuilder5 = sequenceBlob.Append("  ") //(String value)

		if (string6 != 0)
        goto INSN_182E6E9F0
    endif

		INSN_182E6EA08:
		 += 20

		Unity.Mathematics.quaternion quaternion = sequenceBlob.Read<Unity.Mathematics.quaternion>()

		System.String string9 = System.String.Concat()

		System.Text.StringBuilder stringBuilder6 = sequenceBlob.AppendLine(string9) //(String value)

		INSN_182E6EA5A:

		if (stringBuilder6 != 0)
        goto INSN_182E6EAEF
    endif

		Stunlock.Sequencer.NodeMetaData item7 = sequenceBlob.Item
		System.Int32 index2 = item7.Index

		Stunlock.Sequencer.FlowEventBlob item8 = .Item
		ulong local76 = 0
		string6 += 1

		if (local76 >= item8.ChildCount)
        goto INSN_182E6EAEF
    endif
		System.UInt16 childStartIndex2 = item8.ChildStartIndex
		childStartIndex2 += local76

		ProjectM.Sequencer.Debugging.SequenceDebugUtility.AppendStateRecursive()
		System.UInt16 childCount2 = item8.ChildCount
		local76 += 1

		INSN_182E6EAEF:
		return

		INSN_182E6EB09:
		throw new System.NullReferenceException()

		INSN_182E6EB0F:

		INSN_182E6EB2F:

		INSN_182E6EB4F:

		INSN_182E6EB6F:

		INSN_182E6EB8F:

		INSN_182E6EBAF:

		INSN_182E6EBCF:

		INSN_182E6EBEF:

		INSN_182E6EC0F:

		INSN_182E6EC35:

		INSN_182E6EC55:

		INSN_182E6EC75:

		INSN_182E6EC95:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Debugging.SequenceDebugUtility
	static System.Void AppendBlackboardData(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, Stunlock.Sequencer.Blackboard blackboard, Stunlock.Sequencer.SequenceAsset sequenceAsset, System.Text.StringBuilder sb)
		ulong local5 = 0
		ulong local6 = 0

		System.Text.StringBuilder stringBuilder = .Append("  ") //(String value)

		System.Text.StringBuilder stringBuilder2 = .AppendLine("Blackboard Data:") //(String value)

		Stunlock.Sequencer.SequenceInput componentData = .GetComponentData<Stunlock.Sequencer.SequenceInput>(entity) //(Entity entity)

		Stunlock.Sequencer.SequenceInputBlob value = .Value

		if ( > local6)

		    Stunlock.Sequencer.SequenceInputElement item = value.Item
		    ulong local16 = 0
		      = item.
		      = item.
		      = item.

		    System.Text.StringBuilder stringBuilder3 = value.Append("  ") //(String value)
		    ulong local21 = 0

		    System.String string = .ToString()

		    System.String blackboardEntryString = ProjectM.Sequencer.Debugging.SequenceDebugUtility.GetBlackboardEntryString(blackboard, local21, local16, "Blackboard Registers", string) //(Blackboard blackboard, BlackboardRegisterType registerType, Int32 registerIndex, String groupName, String name)

		    System.Text.StringBuilder stringBuilder4 = blackboard.AppendLine(blackboardEntryString) //(String value)
		    local6 += 1
		endif
        

		Stunlock.Sequencer.SequenceBlob value2 = .Value

		if ( <= local6)
            goto INSN_182E6E061
        endif

		Stunlock.Sequencer.GraphDebugRegisterElement item2 = .Item
		  = item2.
		  = item2.
		  = item2.
		  = item2.

		System.Text.StringBuilder stringBuilder5 = .Append("  ") //(String value)

		System.String string2 = .ToString()
		ulong local35 = 0

		System.String string3 = System.String.Concat("[Graph Debug] ", string2) //(String str0, String str1)
		ulong local37 = 0

		System.String string4 = .ToString()

		System.String blackboardEntryString2 = ProjectM.Sequencer.Debugging.SequenceDebugUtility.GetBlackboardEntryString(blackboard, local37, local35, string3, string4) //(Blackboard blackboard, BlackboardRegisterType registerType, Int32 registerIndex, String groupName, String name)

		System.Text.StringBuilder stringBuilder6 = blackboard.AppendLine(blackboardEntryString2) //(String value)
		local6 += 1

		INSN_182E6E061:

		System.Text.StringBuilder stringBuilder7 = blackboard.AppendLine(" ") //(String value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Debugging.SequenceDebugUtility
	static System.String GetBlackboardEntryString(Stunlock.Sequencer.Blackboard blackboard, Stunlock.Sequencer.BlackboardRegisterType registerType, System.Int32 registerIndex, System.String groupName, System.String name)
		System.Int32 local5 = registerType.value__
		System.Int32 local6 = local5 - 1

		if (local6 <= 10)
		     += constant35

		    System.Single single = blackboard.ReadRegister<System.Single>(registerIndex) //(Int32 registerIndex)

		    System.String string = blackboard.ToString("n3") //(String format)

		    Unity.Mathematics.float2 float2 = blackboard.ReadRegister<Unity.Mathematics.float2>(registerIndex) //(Int32 registerIndex)

		    System.String string2 = System.String.Format("float2({0}f, {1}f)", "float2({0}f, {1}f)", "float2({0}f, {1}f)") //(String format, Object arg0, Object arg1)

		    Unity.Mathematics.float3 float3 = .ReadRegister<Unity.Mathematics.float3>()

		    Unity.Mathematics.float4 float4 = .ReadRegister<Unity.Mathematics.float4>()

		    System.Int32 int32 = .ReadRegister<System.Int32>(registerIndex) //(Int32 registerIndex)

		    System.String string3 = .ToString()

		    Unity.Mathematics.int2 int2 = .ReadRegister<Unity.Mathematics.int2>(registerIndex) //(Int32 registerIndex)

		    System.String string4 = System.String.Format("int2({0}, {1})", "int2({0}, {1})", "int2({0}, {1})") //(String format, Object arg0, Object arg1)

		    Unity.Mathematics.int3 int3 = .ReadRegister<Unity.Mathematics.int3>()

		    System.String string5 = System.String.Format("int3({0}, {1}, {2})", "int3({0}, {1}, {2})", "int3({0}, {1}, {2})", "int3({0}, {1}, {2})") //(String format, Object arg0, Object arg1, Object arg2)

		    Unity.Mathematics.int4 int4 = .ReadRegister<Unity.Mathematics.int4>()

		    Unity.Mathematics.quaternion quaternion = .ReadRegister<Unity.Mathematics.quaternion>()

		    Unity.Entities.Entity entity = .ReadRegister<Unity.Entities.Entity>(registerIndex) //(Int32 registerIndex)

		    System.String string6 = .ToString()

		    System.Boolean boolean = .ReadRegister<System.Boolean>(registerIndex) //(Int32 registerIndex)

		    System.String string7 = .ToString()
		endif
        
		System.Int64 local55 = 6
		System.String[] local56 = new System.String[6]

		if ("Parameter: " == 0)
            goto INSN_182E6F2FB
        endif

		if ("Parameter: " == 0)
            goto INSN_182E6F46F
        endif

		INSN_182E6F2FB:
		local56[0] = "Parameter: "

		if (registerIndex == 0)
            goto INSN_182E6F335
        endif

		if ("Parameter: " == 0)
            goto INSN_182E6F48F
        endif

		INSN_182E6F335:
		local56[1] = registerIndex

		if (" Type: " == 0)
            goto INSN_182E6F379
        endif

		if (" Type: " == 0)
            goto INSN_182E6F4AF
        endif

		INSN_182E6F379:
		local56[2] = " Type: "

		if ("Undefined" == 0)
            goto INSN_182E6F3AF
        endif

		if (" Type: " == 0)
            goto INSN_182E6F4CF
        endif

		INSN_182E6F3AF:
		local56[3] = "Undefined"

		if (" Value: " == 0)
            goto INSN_182E6F3F3
        endif

		if (" Value: " == 0)
            goto INSN_182E6F4EF
        endif

		INSN_182E6F3F3:
		local56[4] = " Value: "

		if ("NOT IMPLEMENTED" == 0)
            goto INSN_182E6F429
        endif

		if (" Value: " == 0)
            goto INSN_182E6F50F
        endif

		INSN_182E6F429:
		local56[5] = "NOT IMPLEMENTED"

		System.String string8 = System.String.Concat(local56) //(String[] values)
		return string8
		throw new System.NullReferenceException()

		INSN_182E6F46F:

		INSN_182E6F48F:

		INSN_182E6F4AF:

		INSN_182E6F4CF:

		INSN_182E6F4EF:

		INSN_182E6F50F:


