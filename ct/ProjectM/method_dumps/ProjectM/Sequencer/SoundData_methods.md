Type: SoundData


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SoundData
	System.Void .ctor(Unity.Collections.Allocator allocator)
		System.Int32 local2 = allocator.value__
		ulong local3 = 0

		..ctor()
		ulong local4 = 0
		this.Sounds = local3

		..ctor()
		ulong local5 = 0
		this.Parameters = local4

		..ctor()
		this.Entities = local5
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SoundData
	System.Void Clear()

		this.Clear()

		.Clear()

		.Clear()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SoundData
	System.Void CopyFrom(ProjectM.Sequencer.SoundData other)

		this.Clear()

		Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()

		this.AddRange()
		Unity.Collections.NativeList`1<ProjectM.Sequencer.SoundParameterOutput> parameters = other.Parameters

		Unity.Collections.NativeArray`1<T> nativeArray2 = Unity.Collections.NativeList`1.op_Implicit()

		.AddRange()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> entities = other.Entities

		Unity.Collections.NativeArray`1<T> nativeArray3 = Unity.Collections.NativeList`1.op_Implicit()

		.AddRange()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SoundData
	System.Void Dispose()

		this.Dispose()

		.Dispose()

		.Dispose()
		return


