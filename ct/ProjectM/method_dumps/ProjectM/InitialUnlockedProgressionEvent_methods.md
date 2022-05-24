Type: InitialUnlockedProgressionEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.InitialUnlockedProgressionEvent
	static ProjectM.InitialUnlockedProgressionEvent CreateEvent(Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement> unlockedProgression)
		ulong local2 = 0
		ulong local5 = 0

		System.Int32 length = il2cppMethodInfo.Length

		if (length > 512)

		    System.Int32 length2 = il2cppMethodInfo.Length

		    System.String string = System.String.Format("InitialUnlockedProgressionEvent - UnlockedProgressionElements.Length: {0} is greater than max value: {1}", length2, local9) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        

		System.Int32 length3 = il2cppMethodInfo.Length

		..ctor(0x802, 0x808, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		ulong local15 = 0
		ulong local17 = 0

		..ctor(local2, local17) //(NativeArray`1 buffer, Int32 bitsOffset)
		ulong local18 = 0

		System.Int32 int32 = .WriteRangedInteger(local18, 512, 512) //(Int32 min, Int32 max, Int32 value)

		while (local5 < 512)

		    ProjectM.UnlockedProgressionElement item = il2cppMethodInfo.Item
		    ProjectM.PrefabGUID local22 = item.UnlockedPrefab

		    [instruction error - managed method being called is null]
		    local5 += 1
		endwhile
        

		System.Void* unsafeReadOnlyPtr = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafeReadOnlyPtr<System.Byte>(local2) //(NativeArray`1 nativeArray)

		System.Int32 lengthBytes = .LengthBytes

		Unity.Collections.LowLevel.Unsafe.UnsafeUtility.MemCpy()

		System.Int32 lengthBytes2 = .LengthBytes
		throw new System.MissingMethodException()

		if (local29 != 0)
            goto INSN_182962494
        endif
		return constant47

		INSN_182962494:



	Generated Pseudocode:

	Declaring Type: ProjectM.InitialUnlockedProgressionEvent
	static System.Void ReadEvent(ProjectM.InitialUnlockedProgressionEvent& initialUnlockedProgressionEvent, Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement> unlockedProgression)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 1 = 1
		System.Int32 3 = 3

		..ctor(0x802, 3, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)

		if (constant13 > 0)
		    local3.m_value = local2
		    local3 += 1
		    System.Int32 1 = 1
		endif
        
		ulong local5 = 0

		..ctor(local2, local3, local5) //(NativeArray`1 buffer, Int32 bitsToRead, Int32 readPosition)
		ulong local7 = 0

		System.Int32 int32 = .ReadRangedInteger(local7, 512) //(Int32 min, Int32 max)

		while (local3 < int32)

		    [instruction error - managed method being called is null]

		    System.Int32 length = unlockedProgression.Length

		    if (local3 < length)

		        ProjectM.UnlockedProgressionElement item = unlockedProgression.Item
		        ProjectM.PrefabGUID local13 = item.UnlockedPrefab

		        [instruction error - managed method being called is null]

		        if (item != 0)
                    goto INSN_1829626A6
                endif
		        local3 += 1
		    endif
            

		    System.Int32 int322 = unlockedProgression.Add()

		    INSN_1829626A6:
		    local3 += 1
		endwhile
        
		throw new System.MissingMethodException()

		if (local15 != 0)
            goto INSN_1829626F7
        endif
		return

		INSN_1829626F7:



	Generated Pseudocode:

	Declaring Type: ProjectM.InitialUnlockedProgressionEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)
		ulong local2 = 0
		ulong local3 = 0

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		if (constant3 > local2)

		    netBuffer.Write(local3) //(Byte source)
		    local2 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InitialUnlockedProgressionEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)
		ulong local3 = 0

		System.Int32 int32 = netBuffer.ReadRangedInteger(local3, 0x802) //(Int32 min, Int32 max)
		ulong local5 = 0
		this.DataLength = int32

		if (int32 > 0)

		    System.Byte byte = netBuffer.ReadByte()
		    this.Data = byte
		    local5 += 1
		endif
        
		return


