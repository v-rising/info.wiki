Type: GraphWriter


	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.GraphWriter
	System.Int32 get_Position()
		System.Int32 Position = this.<Position>k__BackingField
		return Position



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.GraphWriter
	System.Void set_Position(System.Int32 value)
		this.<Position>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.GraphWriter
	System.Void .ctor(Unity.Collections.NativeArray`1<System.Byte> programBuffer)

		System.Void* unsafePtr = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafePtr<System.Byte>()
		this._Program = unsafePtr
		this.<Position>k__BackingField = 0
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.GraphWriter
	System.Void Write(T value)
		System.Int32 Position = this.<Position>k__BackingField
		 += Position
		this.<Position>k__BackingField = 
		return


