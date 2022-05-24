Type: <>c__DisplayClass_OnUpdate_LambdaJob4


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.WallpaperInstanceBuffer>& instanceBuffer, ProjectM.Wallpaper_TwoSplits& wallpaper, Unity.Transforms.LocalToWorld& localToWorld, ProjectM.WallpaperStyles& styles, ProjectM.WallpaperForceDamaged& forceDamaged)
		. = 0
		ProjectM.WallpaperOrientation overrideOrientation = wallpaper.OverrideOrientation
		System.Byte activeOverride = wallpaper.ActiveOverride

		ProjectM.Presentation.WallpaperSystem.UpdateActive()
		Unity.Collections.NativeList`1<ProjectM.Presentation.WallpaperSystem/WallpaperToInstantiate> wallpapersToInstantiate = this.wallpapersToInstantiate
		Unity.Entities.EntityCommandBuffer entityCommandBuffer = this.entityCommandBuffer
		ProjectM.WallpaperOrientation overrideOrientation2 = wallpaper.OverrideOrientation
		System.Byte activeOverride2 = wallpaper.ActiveOverride
		System.Byte activeIndex_180 = wallpaper.ActiveIndex_180

		ProjectM.Presentation.WallpaperSystem.UpdateActive()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void ReadFromDisplayClass(ProjectM.Presentation.WallpaperSystem/<>c__DisplayClass5_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.entityManager = entityManager
		this.prefabLookupMap = prefabLookupMap
		Unity.Entities.EntityCommandBuffer entityCommandBuffer = displayClass.entityCommandBuffer
		this.entityCommandBuffer = entityCommandBuffer
		Unity.Collections.NativeList`1<ProjectM.Presentation.WallpaperSystem/WallpaperToInstantiate> wallpapersToInstantiate = displayClass.wallpapersToInstantiate
		this.wallpapersToInstantiate = wallpapersToInstantiate
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void WriteToDisplayClass(ProjectM.Presentation.WallpaperSystem/<>c__DisplayClass5_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.entityManager = constant1
		displayClass.prefabLookupMap = prefabLookupMap
		Unity.Entities.EntityCommandBuffer entityCommandBuffer = this.entityCommandBuffer
		displayClass.entityCommandBuffer = entityCommandBuffer
		Unity.Collections.NativeList`1<ProjectM.Presentation.WallpaperSystem/WallpaperToInstantiate> wallpapersToInstantiate = this.wallpapersToInstantiate
		displayClass.wallpapersToInstantiate = wallpapersToInstantiate
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob4/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Wallpaper_TwoSplits> runtime_wallpaper = runtimes.runtime_wallpaper
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.WallpaperStyles> runtime_styles = runtimes.runtime_styles
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob4/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.Wallpaper_TwoSplits wallpaper_TwoSplits = .For(local5) //(Int32 i)

		    Unity.Transforms.LocalToWorld localToWorld = .For(local5) //(Int32 i)

		    ProjectM.WallpaperStyles wallpaperStyles = .For(local5) //(Int32 i)

		    ProjectM.WallpaperForceDamaged wallpaperForceDamaged = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void ScheduleTimeInitialize(ProjectM.Presentation.WallpaperSystem componentSystem, ProjectM.Presentation.WallpaperSystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(WallpaperSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob4
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob4/ProjectM.Presentation.RunWithoutJobSystem_000002A6$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob4
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob4 <>c__DisplayClass_OnUpdate_LambdaJob4 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob4>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob4>()
		return


