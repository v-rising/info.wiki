Type: Blackboard


	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.Blackboard
	System.Void .ctor(Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement> blackboardBuffer)
		ulong local2 = 0

		Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = .Reinterpret<System.Byte>()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		Unity.Collections.NativeSlice`1<T> nativeSlice = Unity.Collections.NativeSlice`1.op_Implicit()

		System.Void* unsafePtr = Unity.Collections.LowLevel.Unsafe.NativeSliceUnsafeUtility.GetUnsafePtr<System.Byte>()
		this._Data = unsafePtr
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.Blackboard
	System.Void .ctor(Unity.Collections.NativeArray`1<System.Byte> blackboardArray)

		Unity.Collections.NativeSlice`1<T> nativeSlice = Unity.Collections.NativeSlice`1.op_Implicit()

		System.Void* unsafePtr = Unity.Collections.LowLevel.Unsafe.NativeSliceUnsafeUtility.GetUnsafePtr<System.Byte>()
		this._Data = unsafePtr
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.Blackboard
	System.Void .ctor(Unity.Collections.NativeSlice`1<System.Byte> blackboardArray)

		System.Void* unsafePtr = Unity.Collections.LowLevel.Unsafe.NativeSliceUnsafeUtility.GetUnsafePtr<System.Byte>()
		this._Data = unsafePtr
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.Blackboard
	System.Void .ctor(System.Void* blackboardPtr, System.Int32 length)
		this._Data = blackboardPtr
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.Blackboard
	T ReadRegister(System.Int32 registerIndex)

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.Blackboard
	System.Void WriteRegister(System.Int32 registerIndex, T value)
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.Blackboard
	System.Void CopyRegister(System.Int32 fromRegisterIndex, System.Int32 toRegisterIndex, Stunlock.Sequencer.BlackboardRegisterType registerType)
		System.Int32 local4 = registerType.value__
		System.Int32 local5 = local4 - 1

		if (local5 <= 12)
		     += constant17
		    return
		endif
        
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.Blackboard
	System.Void CopyRegister(System.Int32 fromRegisterIndex, System.Int32 toRegisterIndex)
		//UNKNOWN CLASS OFFSET READ HERE
		  = fromRegisterIndex.
		fromRegisterIndex = toRegisterIndex
		//UNKNOWN CLASS OFFSET READ HERE
		return


