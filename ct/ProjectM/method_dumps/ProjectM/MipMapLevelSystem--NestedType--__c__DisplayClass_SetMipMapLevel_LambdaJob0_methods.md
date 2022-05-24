Type: <>c__DisplayClass_SetMipMapLevel_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.MipMapLevelSystem/ProjectM.<>c__DisplayClass_SetMipMapLevel_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Rendering.RenderMesh& renderMesh)
		UnityEngine.Material material = renderMesh.material

		UnityEngine.Texture mainTexture = material.mainTexture
		ulong local8 = 0

		ProjectM.MipMapLevelSystem.UpdateMipMapLevel()
		System.Collections.Generic.List`1<System.String> texturePropertiesName = this.texturePropertiesName

		texturePropertiesName.Clear()
		UnityEngine.Material material2 = renderMesh.material
		System.Collections.Generic.List`1<System.String> texturePropertiesName2 = this.texturePropertiesName

		material2.GetTexturePropertyNames(texturePropertiesName2) //(List`1 outNames)
		System.Collections.Generic.List`1<System.String> texturePropertiesName3 = this.texturePropertiesName
		System.Int32 32 = 32

		while (local8 < )
		    UnityEngine.Material material3 = renderMesh.material
		    ulong local15 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = texturePropertiesName3._items
		     local18 = _items[]

		    UnityEngine.Texture texture = material3.GetTexture()

		    ProjectM.MipMapLevelSystem.UpdateMipMapLevel()
		    System.Collections.Generic.List`1<System.String> texturePropertiesName4 = this.texturePropertiesName
		    local8 += 1
		     += 8
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MipMapLevelSystem/ProjectM.<>c__DisplayClass_SetMipMapLevel_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.MipMapLevelSystem/<>c__DisplayClass5_0& displayClass)
		this.level = constant1
		System.Int32 minimumLevel = displayClass.minimumLevel
		this.minimumLevel = minimumLevel
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		System.Collections.Generic.List`1<System.String> texturePropertiesName = displayClass.texturePropertiesName
		this.entityManager = entityManager
		this.texturePropertiesName = texturePropertiesName



	Generated Pseudocode:

	Declaring Type: ProjectM.MipMapLevelSystem/ProjectM.<>c__DisplayClass_SetMipMapLevel_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.MipMapLevelSystem/<>c__DisplayClass5_0& displayClass)
		displayClass.level = constant1
		System.Int32 minimumLevel = this.minimumLevel
		displayClass.minimumLevel = minimumLevel
		Unity.Entities.EntityManager entityManager = this.entityManager
		displayClass.entityManager = entityManager
		System.Collections.Generic.List`1<System.String> texturePropertiesName = this.texturePropertiesName
		displayClass.texturePropertiesName = texturePropertiesName



	Generated Pseudocode:

	Declaring Type: ProjectM.MipMapLevelSystem/ProjectM.<>c__DisplayClass_SetMipMapLevel_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.MipMapLevelSystem/ProjectM.<>c__DisplayClass_SetMipMapLevel_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MipMapLevelSystem/ProjectM.<>c__DisplayClass_SetMipMapLevel_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.MipMapLevelSystem/ProjectM.<>c__DisplayClass_SetMipMapLevel_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		if (constant1 == 0)
		endif
        

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count <= 0)
            goto INSN_182038D68
        endif

		Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_ISharedComponentData`1/Runtime<Unity.Rendering.RenderMesh> runtime_renderMesh = runtimes.runtime_renderMesh
		  = runtimes.

		this.OriginalLambdaBody()
		local5 += 1

		INSN_182038D68:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MipMapLevelSystem/ProjectM.<>c__DisplayClass_SetMipMapLevel_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.MipMapLevelSystem componentSystem, ProjectM.MipMapLevelSystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MipMapLevelSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MipMapLevelSystem/ProjectM.<>c__DisplayClass_SetMipMapLevel_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MipMapLevelSystem/ProjectM.<>c__DisplayClass_SetMipMapLevel_LambdaJob0 <>c__DisplayClass_SetMipMapLevel_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.MipMapLevelSystem/ProjectM.<>c__DisplayClass_SetMipMapLevel_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.MipMapLevelSystem/ProjectM.<>c__DisplayClass_SetMipMapLevel_LambdaJob0>()
		return


