Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportPlayersOutOfCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation, ProjectM.LastTranslation& lastTranslation, ProjectM.PlayerCharacter& playerCharacter, ProjectM.MapCollision& mapCollision, ProjectM.IsSpellControlled& isSpellControlled)

		System.Boolean boolean = ProjectM.ModifiableBool.op_Implicit()
		  = this.
		  = translation.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.

		System.Boolean boolean2 = ProjectM.Tiles.TileMapCollisionMath.CheckStaticCircle()

		if (boolean2 == False)
		      = translation.
		else

		    System.Boolean boolean3 = ProjectM.ModifiableBool.op_Implicit()

		    if (boolean3 != False)

		        System.Boolean boolean4 = ProjectM.ModifiableBool.op_Implicit()

		        if (boolean4 == False)
		              = this.
		              = this.
		              = this.
		              = this.
		              = this.
		              = this.
		              = this.
		              = this.
		              = this.
		              = this.

		            System.Boolean boolean5 = ProjectM.Tiles.TileMapCollisionMath.CheckStaticCircle()

		            if (boolean5 == False)
		                  = translation.

		                Unity.Mathematics.float3 float3 = Float2Extensions.Float3FromXz()
		                System.Single single = float3.z
		                translation. = single
		                  = translation.

		                Unity.Mathematics.float3 float32 = Float2Extensions.Float3FromXz()
		                System.Single single2 = float32.z
		                lastTranslation. = single2
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportPlayersOutOfCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.TeleportPlayersOutOfCollisionSystem/<>c__DisplayClass4_0& displayClass)
		  = displayClass.
		this.mapData = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportPlayersOutOfCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.TeleportPlayersOutOfCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.LastTranslation> runtime_lastTranslation = runtimes.runtime_lastTranslation
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.MapCollision> runtime_mapCollision = runtimes.runtime_mapCollision
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportPlayersOutOfCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.TeleportPlayersOutOfCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.LastTranslation lastTranslation = .For(local5) //(Int32 i)

		    ProjectM.PlayerCharacter playerCharacter = .For(local5) //(Int32 i)

		    ProjectM.MapCollision mapCollision = .For(local5) //(Int32 i)

		    ProjectM.IsSpellControlled isSpellControlled = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportPlayersOutOfCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.TeleportPlayersOutOfCollisionSystem componentSystem, ProjectM.TeleportPlayersOutOfCollisionSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(TeleportPlayersOutOfCollisionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return


