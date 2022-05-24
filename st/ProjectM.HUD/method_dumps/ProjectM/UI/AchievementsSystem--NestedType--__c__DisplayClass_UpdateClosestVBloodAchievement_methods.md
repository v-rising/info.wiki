Type: <>c__DisplayClass_UpdateClosestVBloodAchievement


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_UpdateClosestVBloodAchievement
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.VBloodConsumeSource& src, Unity.Transforms.Translation& translation)
		  = translation.
		ulong local5 = 0

		if (local5 <= this.maxDistance)
		    ProjectM.UI.AchievementsSystem <>4__this = this.<>4__this
		    ProjectM.UI.AchievementsParent _AchievementParent = <>4__this._AchievementParent

		    System.Boolean isAchievementClaimedV2 = _AchievementParent.IsAchievementClaimedV2()

		    if (isAchievementClaimedV2 == False)

		        if (src.RequiresDiscovering != isAchievementClaimedV2)
		            ProjectM.UI.AchievementsSystem <>4__this2 = this.<>4__this
		            ProjectM.UI.AchievementsParent _AchievementParent2 = <>4__this2._AchievementParent

		            System.Boolean isAchievementDiscovered = _AchievementParent2.IsAchievementDiscovered()

		            if (isAchievementDiscovered == False)
                        goto INSN_1805D5CB4
                    endif
		        endif
                
		        ProjectM.PrefabGUID closestVBloodAchievement = this.closestVBloodAchievement

		        [instruction error - managed method being called is null]

		        if (isAchievementClaimedV2 != False)
                    goto INSN_1805D5CAA
                endif
		        System.Single closestDistance = this.closestDistance

		        if (closestDistance <= local5)
                    goto INSN_1805D5CB4
                endif

		        INSN_1805D5CAA:
		        this.closestVBloodAchievement = constant19
		        this.closestDistance = local5
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_UpdateClosestVBloodAchievement
	System.Void ReadFromDisplayClass(ProjectM.UI.AchievementsSystem/<>c__DisplayClass12_2 displayClass)
		System.Single maxDistance = displayClass.maxDistance
		ProjectM.UI.AchievementsSystem/<>c__DisplayClass12_0 cS$<>8__locals2 = displayClass.CS$<>8__locals2
		this.maxDistance = maxDistance
		ProjectM.UI.AchievementsSystem <>4__this = cS$<>8__locals2.<>4__this
		this.<>4__this = <>4__this
		ProjectM.UI.AchievementsSystem/<>c__DisplayClass12_0 cS$<>8__locals22 = displayClass.CS$<>8__locals2
		ProjectM.PrefabGUID closestVBloodAchievement = cS$<>8__locals22.closestVBloodAchievement
		this.closestVBloodAchievement = closestVBloodAchievement
		System.Single closestDistance = displayClass.closestDistance
		this.closestDistance = closestDistance
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_UpdateClosestVBloodAchievement
	System.Void WriteToDisplayClass(ProjectM.UI.AchievementsSystem/<>c__DisplayClass12_2 displayClass)
		System.Single maxDistance = this.maxDistance
		ProjectM.UI.AchievementsSystem/<>c__DisplayClass12_0 cS$<>8__locals2 = displayClass.CS$<>8__locals2
		displayClass.playerPosition.y = 
		displayClass.playerPosition = 
		displayClass.maxDistance = maxDistance
		ProjectM.UI.AchievementsSystem <>4__this = this.<>4__this
		cS$<>8__locals2.<>4__this = <>4__this
		ProjectM.UI.AchievementsSystem/<>c__DisplayClass12_0 cS$<>8__locals22 = displayClass.CS$<>8__locals2
		ProjectM.PrefabGUID closestVBloodAchievement = this.closestVBloodAchievement
		cS$<>8__locals22.closestVBloodAchievement = closestVBloodAchievement
		System.Single closestDistance = this.closestDistance
		displayClass.closestDistance = closestDistance
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_UpdateClosestVBloodAchievement
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_UpdateClosestVBloodAchievement/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_UpdateClosestVBloodAchievement
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_UpdateClosestVBloodAchievement/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.VBloodConsumeSource vBloodConsumeSource = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_UpdateClosestVBloodAchievement
	System.Void ScheduleTimeInitialize(ProjectM.UI.AchievementsSystem componentSystem, ProjectM.UI.AchievementsSystem/<>c__DisplayClass12_2 displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AchievementsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass12_2 displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_UpdateClosestVBloodAchievement
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_UpdateClosestVBloodAchievement <>c__DisplayClass_UpdateClosestVBloodAchievement = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_UpdateClosestVBloodAchievement>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_UpdateClosestVBloodAchievement>()
		return


