Type: SequencerEntityAssociationSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequencerEntityAssociationSystem
	static Unity.Entities.Entity CreateFakeEntity(Unity.Collections.NativeReference`1<System.Int32> idCounter)

		System.Int32 value = idCounter.Value
		System.Int32 local3 = value + 1

		idCounter.Value = local3
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequencerEntityAssociationSystem
	System.Void OnCreate()
		ulong local1 = 0
		System.Int32 20 = 20
		System.Int32 4 = 4

		..ctor(20, 4) //(Int32 capacity, Allocator allocator)
		ulong local2 = 0
		this.FakeEntityToRealEntityMap = local1
		System.Int32 4 = 4
		System.Int32 1 = 1

		..ctor(4, 1) //(Allocator allocator, NativeArrayOptions options)
		ulong local4 = 0
		this.IdCounter = local2

		base.Enabled = local4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequencerEntityAssociationSystem
	System.Void RemoveEntity(Unity.Entities.Entity entity)

		System.Boolean boolean = .Remove(entity) //(TKey key)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequencerEntityAssociationSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequencerEntityAssociationSystem
	System.Void OnUpdate()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequencerEntityAssociationSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequencerEntityAssociationSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


