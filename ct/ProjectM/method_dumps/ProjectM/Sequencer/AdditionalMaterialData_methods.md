Type: AdditionalMaterialData


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialData
	System.Void .ctor(Unity.Collections.Allocator allocator)
		System.Int32 local2 = allocator.value__
		ulong local3 = 0

		..ctor()
		ulong local4 = 0
		this.AdditionalMaterials = local3

		..ctor()
		this.Entities = local4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialData
	System.Void Clear()

		this.Clear()

		.Clear()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialData
	System.Void CopyFrom(ProjectM.Sequencer.AdditionalMaterialData other)

		this.Clear()

		.Clear()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> entities = other.Entities

		Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()

		this.AddRange()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> entities2 = other.Entities

		Unity.Collections.NativeArray`1<T> nativeArray2 = Unity.Collections.NativeList`1.op_Implicit()

		.AddRange()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialData
	System.Void Dispose()

		this.Dispose()

		.Dispose()
		return


