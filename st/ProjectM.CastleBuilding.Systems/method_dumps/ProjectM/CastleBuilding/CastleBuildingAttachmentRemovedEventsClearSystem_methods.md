Type: CastleBuildingAttachmentRemovedEventsClearSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentRemovedEventsClearSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleBuildingAttachmentRemovedEvent>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._LastFrameEventsQuery = constant12
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentRemovedEventsClearSystem
	System.Void OnUpdate()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.EntityQuery _LastFrameEventsQuery = this._LastFrameEventsQuery

		.DestroyEntity(_LastFrameEventsQuery) //(EntityQuery entityQuery)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentRemovedEventsClearSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentRemovedEventsClearSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


