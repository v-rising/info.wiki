Type: DeserializationJobData


	Generated Pseudocode:

	Declaring Type: ProjectM.DeserializationJobData
	System.Void .ctor(ProjectM.DeserializationJobData/HeaderData header, System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> oldTypeIndexToNewTypeIndex)
		System.Collections.Generic.List`1<ProjectM.DeserializationJobData/DeserializedArchetype> list = new System.Collections.Generic.List`1<ProjectM.DeserializationJobData/DeserializedArchetype>()

		list..ctor()
		this.Archetypes = list
		System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,ProjectM.DeserializationJobData/DeserializedArchetype> dictionary = new System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,ProjectM.DeserializationJobData/DeserializedArchetype>()

		dictionary..ctor()
		this.EntityToArchetype = dictionary

		base..ctor()
		this.Header = header
		this.OldTypeIndexToNewTypeIndex = oldTypeIndexToNewTypeIndex
		ulong local6 = 0
		System.Int32 3 = 3

		..ctor(0x30D40, 3) //(Int32 capacity, Allocator allocator)
		this.OldToNewEntities = local6
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeserializationJobData
	System.Void Dispose()
		ulong local2 = 0
		ulong local3 = 0
		ProjectM.DeserializationJobData/HeaderData header = this.Header

		header.Dispose()
		System.Collections.Generic.List`1<ProjectM.DeserializationJobData/DeserializedArchetype> archetypes = this.Archetypes

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    local2.Dispose()
		endif
        

		.Dispose()

		if (local11 != 0)
            goto INSN_1824286C2
        endif

		.Dispose()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1824286C2:


