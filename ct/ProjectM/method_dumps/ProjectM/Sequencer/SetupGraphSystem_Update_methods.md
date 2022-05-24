Type: SetupGraphSystem_Update


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SetupGraphSystem_Update
	Stunlock.Sequencer.GraphPlaybackType GetPlaybackType()
		return 2



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SetupGraphSystem_Update
	Unity.Entities.EntityQuery GetEntityQuery()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[5]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Stunlock.Sequencer.BlackboardElement>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Stunlock.Sequencer.GraphProgramElement>()
		local1[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Stunlock.Sequencer.GraphEvent>()
		local1[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Stunlock.Sequencer.EventStateElement>()
		local1[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Sequencer.RunSetupGraphTag>()
		local1[4] = componentType5

		[instruction error - managed method being called is null]
		this. = constant25
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SetupGraphSystem_Update
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SetupGraphSystem_Update
	System.Void OnCreateForCompiler()

		base.OnCreateForCompiler()
		return


