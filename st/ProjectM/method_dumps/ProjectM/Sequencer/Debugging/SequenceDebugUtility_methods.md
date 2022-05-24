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
                        goto INSN_184CB328F
                    endif
		        endif
                
		        local29[0] = string3
		        Stunlock.Sequencer.FlowTypeEnum flowType = item5.FlowType

		        if (flowType == constant70)
                    goto INSN_184CB2C13
                endif

		        if (flowType == constant72)
                    goto INSN_184CB32AF
                endif

		        INSN_184CB2C13:
		        local29[1] = flowType
		        System.UInt16 childStartIndex = item5.ChildStartIndex

		        if (childStartIndex == constant76)
                    goto INSN_184CB2C65
                endif

		        if (childStartIndex == constant78)
                    goto INSN_184CB32CF
                endif

		        INSN_184CB2C65:
		        local29[2] = childStartIndex
		        System.UInt16 childCount = item5.ChildCount
		        childStartIndex = childCount

		        if (childCount == constant82)
                    goto INSN_184CB2CB7
                endif

		        if (childCount == constant84)
                    goto INSN_184CB32EF
                endif

		        INSN_184CB2CB7:
		        local29[3] = childStartIndex

		        System.String string4 = System.String.Format("{0}({1}) ({2}-{3})", local29) //(String format, Object[] args)
		    endif
            
		endif
        
		ulong local38 = 0

		if ( <= 0)
            goto INSN_184CB2D16
        endif

		System.Text.StringBuilder stringBuilder = sequenceBlob.Append("  ") //(String value)
		local38 += 1
		endwhile
    
		goto INSN_184CB3289
    

		System.Single single = sequenceBlob.Read<System.Single>(local38) //(Blackboard blackboard)
		ulong local42 = 0

		System.Globalization.CultureInfo invariantCulture = System.Globalization.CultureInfo.InvariantCulture

		System.String string5 = local42.ToString(invariantCulture) //(IFormatProvider provider)
		System.Int64 local46 = 5
		System.Object[] local47 = new System.Object[5]

		if (item2 == 0)
        goto INSN_184CB2DBD
    endif

		if (local47 == 0)
        goto INSN_184CB330F
    endif

		INSN_184CB2DBD:
		local47[0] = item2

		if (local47 == 0)
        goto INSN_184CB2E10
    endif

		if (local47 == 0)
        goto INSN_184CB332F
    endif

		INSN_184CB2E10:
		local47[1] = local47

		if (local47 == 0)
        goto INSN_184CB2E67
    endif

		if (local47 == 0)
        goto INSN_184CB334F
    endif

		INSN_184CB2E67:
		local47[2] = local47

		if (local47 == 0)
        goto INSN_184CB2EBE
    endif

		if (local47 == 0)
        goto INSN_184CB336F
    endif

		INSN_184CB2EBE:
		local47[3] = local47

		if (local47 == 0)
        goto INSN_184CB2F00
    endif

		if (local47 == 0)
        goto INSN_184CB338F
    endif

		INSN_184CB2F00:
		local47[4] = local47

		System.String string6 = System.String.Format("{0} - Status: {1} - PlaybackSpeed: {2} - time: {3} duration: {4}", local47) //(String format, Object[] args)
		System.Int64 local50 = 4
		  = new [4]

		if (local47 == 0)
        goto INSN_184CB2F6F
    endif

		if (string6 == 0)
        goto INSN_184CB33B5
    endif

		INSN_184CB2F6F:
		local47. = local47

		if (string6 == 0)
        goto INSN_184CB2FC2
    endif

		if (string6 == 0)
        goto INSN_184CB33D5
    endif

		INSN_184CB2FC2:
		string6. = string6

		if (string6 == 0)
        goto INSN_184CB3019
    endif

		if (string6 == 0)
        goto INSN_184CB33F5
    endif

		INSN_184CB3019:
		string6. = string6

		if (string6 == 0)
        goto INSN_184CB3070
    endif

		if (string6 == 0)
        goto INSN_184CB3415
    endif

		INSN_184CB3070:
		string6. = string6

		System.String string7 = System.String.Format()

		System.Text.StringBuilder stringBuilder2 = sequenceBlob.AppendLine(string7) //(String value)

		if (stringBuilder2 != 5)
        goto INSN_184CB31DA
    endif

		ProjectM.Sequencer.ParticleEvent item6 = .Item

		if (string6 <= 0)
        goto INSN_184CB310C
    endif

		System.Text.StringBuilder stringBuilder3 = sequenceBlob.Append("  ") //(String value)

		if (string6 != 0)
        goto INSN_184CB30F0
    endif

		INSN_184CB310C:

		Unity.Mathematics.float3 float3 = sequenceBlob.Read<Unity.Mathematics.float3>()

		System.String string8 = System.String.Concat()

		System.Text.StringBuilder stringBuilder4 = sequenceBlob.AppendLine(string8) //(String value)

		if (string6 <= 0)
        goto INSN_184CB3188
    endif

		System.Text.StringBuilder stringBuilder5 = sequenceBlob.Append("  ") //(String value)

		if (string6 != 0)
        goto INSN_184CB3170
    endif

		INSN_184CB3188:
		 += 20

		Unity.Mathematics.quaternion quaternion = sequenceBlob.Read<Unity.Mathematics.quaternion>()

		System.String string9 = System.String.Concat()

		System.Text.StringBuilder stringBuilder6 = sequenceBlob.AppendLine(string9) //(String value)

		INSN_184CB31DA:

		if (stringBuilder6 != 0)
        goto INSN_184CB326F
    endif

		Stunlock.Sequencer.NodeMetaData item7 = sequenceBlob.Item
		System.Int32 index2 = item7.Index

		Stunlock.Sequencer.FlowEventBlob item8 = .Item
		ulong local76 = 0
		string6 += 1

		if (local76 >= item8.ChildCount)
        goto INSN_184CB326F
    endif
		System.UInt16 childStartIndex2 = item8.ChildStartIndex
		childStartIndex2 += local76

		ProjectM.Sequencer.Debugging.SequenceDebugUtility.AppendStateRecursive()
		System.UInt16 childCount2 = item8.ChildCount
		local76 += 1

		INSN_184CB326F:
		return

		INSN_184CB3289:
		throw new System.NullReferenceException()

		INSN_184CB328F:

		INSN_184CB32AF:

		INSN_184CB32CF:

		INSN_184CB32EF:

		INSN_184CB330F:

		INSN_184CB332F:

		INSN_184CB334F:

		INSN_184CB336F:

		INSN_184CB338F:

		INSN_184CB33B5:

		INSN_184CB33D5:

		INSN_184CB33F5:

		INSN_184CB3415:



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
            goto INSN_184CB27E1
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

		INSN_184CB27E1:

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
            goto INSN_184CB3A7B
        endif

		if ("Parameter: " == 0)
            goto INSN_184CB3BEF
        endif

		INSN_184CB3A7B:
		local56[0] = "Parameter: "

		if (registerIndex == 0)
            goto INSN_184CB3AB5
        endif

		if ("Parameter: " == 0)
            goto INSN_184CB3C0F
        endif

		INSN_184CB3AB5:
		local56[1] = registerIndex

		if (" Type: " == 0)
            goto INSN_184CB3AF9
        endif

		if (" Type: " == 0)
            goto INSN_184CB3C2F
        endif

		INSN_184CB3AF9:
		local56[2] = " Type: "

		if ("Undefined" == 0)
            goto INSN_184CB3B2F
        endif

		if (" Type: " == 0)
            goto INSN_184CB3C4F
        endif

		INSN_184CB3B2F:
		local56[3] = "Undefined"

		if (" Value: " == 0)
            goto INSN_184CB3B73
        endif

		if (" Value: " == 0)
            goto INSN_184CB3C6F
        endif

		INSN_184CB3B73:
		local56[4] = " Value: "

		if ("NOT IMPLEMENTED" == 0)
            goto INSN_184CB3BA9
        endif

		if (" Value: " == 0)
            goto INSN_184CB3C8F
        endif

		INSN_184CB3BA9:
		local56[5] = "NOT IMPLEMENTED"

		System.String string8 = System.String.Concat(local56) //(String[] values)
		return string8
		throw new System.NullReferenceException()

		INSN_184CB3BEF:

		INSN_184CB3C0F:

		INSN_184CB3C2F:

		INSN_184CB3C4F:

		INSN_184CB3C6F:

		INSN_184CB3C8F:


