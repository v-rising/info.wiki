Type: GraphReader


	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.GraphReader
	System.Int32 get_Position()
		System.Int32 Position = this.<Position>k__BackingField
		return Position



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.GraphReader
	System.Void set_Position(System.Int32 value)
		this.<Position>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.GraphReader
	System.Void .ctor(Unity.Collections.NativeArray`1<System.Byte> programBuffer, System.Int32 position)

		System.Void* unsafeReadOnlyPtr = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafeReadOnlyPtr<System.Byte>()
		this._Program = unsafeReadOnlyPtr
		this.<Position>k__BackingField = position
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.GraphReader
	T Read()
		System.Int32 Position = this.<Position>k__BackingField
		//UNKNOWN CLASS OFFSET READ HERE
		 += Position
		this.<Position>k__BackingField = 
		return 


