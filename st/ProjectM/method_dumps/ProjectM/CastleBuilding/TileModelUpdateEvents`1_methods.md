Type: TileModelUpdateEvents`1


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TileModelUpdateEvents`1
	Unity.Entities.EntityQuery MakeEnabledQuery(Unity.Entities.ComponentType[] componentTypes)
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]

		Unity.Entities.EntityQueryDesc entityQueryDesc = ProjectM.TileModelQueryDesc.QueryEnabledTileModels()

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_184E1E44A
            endif
		endif
        
		local2[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this. = constant16
		return this
		throw new System.NullReferenceException()

		INSN_184E1E44A:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TileModelUpdateEvents`1
	Unity.Entities.EntityCommandBufferSystem GetBarrier()

		Unity.Entities.World world = base.World

		ProjectM.CastleBuilding.TileModelEventsBarrier orCreateSystem = world.GetOrCreateSystem<ProjectM.CastleBuilding.TileModelEventsBarrier>()
		return orCreateSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TileModelUpdateEvents`1
	System.Void .ctor()

		base.Update()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TileModelUpdateEvents`1
	System.Void OnCreateForCompiler()

		base.Update()
		return
		throw new System.NullReferenceException()


