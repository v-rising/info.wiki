Type: <>c__DisplayClass_TileModelSpatialLookupMap


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_TileModelSpatialLookupMap
	System.Void OriginalLambdaBody()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> restrictionAreas = this.restrictionAreas

		ProjectM.Tiles.TileModelSpatialLookupShared.GetEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_TileModelSpatialLookupMap
	System.Void ReadFromDisplayClass(ProjectM.UI.MiniMapHUDSystem/<>c__DisplayClass21_1 displayClass)
		ProjectM.BoundsMinMax playerBounds = displayClass.playerBounds
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> boundsType = displayClass.spatialLookupMap.BoundsType
		this.playerBounds = playerBounds
		ProjectM.Tiles.SpatialLookupParams spatialLookupMap = displayClass.spatialLookupMap
		this.spatialLookupMap = spatialLookupMap
		Unity.Entities.LookupCache m_Cache = displayClass.spatialLookupMap.BoundsType.m_Cache
		this.spatialLookupMap.BoundsType = boundsType
		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> destroyType = displayClass.spatialLookupMap.DestroyType
		this.spatialLookupMap.BoundsType.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.spatialLookupMap.DestroyType.m_Cache
		this.spatialLookupMap.DestroyType = destroyType
		this.spatialLookupMap.DestroyType.m_Cache = m_Cache2
		Unity.Collections.NativeList`1<Unity.Entities.Entity> restrictionAreas = displayClass.restrictionAreas
		this.restrictionAreas = restrictionAreas
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_TileModelSpatialLookupMap
	System.Void WriteToDisplayClass(ProjectM.UI.MiniMapHUDSystem/<>c__DisplayClass21_1 displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> boundsType = this.spatialLookupMap.BoundsType
		displayClass.playerBounds = constant2
		ProjectM.Tiles.SpatialLookupParams spatialLookupMap = this.spatialLookupMap
		displayClass.spatialLookupMap = spatialLookupMap
		Unity.Entities.LookupCache m_Cache = this.spatialLookupMap.BoundsType.m_Cache
		displayClass.spatialLookupMap.BoundsType = boundsType
		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> destroyType = this.spatialLookupMap.DestroyType
		displayClass.spatialLookupMap.BoundsType.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.spatialLookupMap.DestroyType.m_Cache
		displayClass.spatialLookupMap.DestroyType = destroyType
		displayClass.spatialLookupMap.DestroyType.m_Cache = m_Cache2
		Unity.Collections.NativeList`1<Unity.Entities.Entity> restrictionAreas = this.restrictionAreas
		displayClass.restrictionAreas = restrictionAreas
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_TileModelSpatialLookupMap
	System.Void Execute()

		this.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_TileModelSpatialLookupMap
	System.Void ScheduleTimeInitialize(ProjectM.UI.MiniMapHUDSystem componentSystem, ProjectM.UI.MiniMapHUDSystem/<>c__DisplayClass21_1 displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass21_1 displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_TileModelSpatialLookupMap
	static System.Void RunWithoutJobSystem(System.Void* jobData)

		ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_TileModelSpatialLookupMap/ProjectM.UI.RunWithoutJobSystem_00000F1A$BurstDirectCall.Invoke(jobData) //(Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_TileModelSpatialLookupMap
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return


