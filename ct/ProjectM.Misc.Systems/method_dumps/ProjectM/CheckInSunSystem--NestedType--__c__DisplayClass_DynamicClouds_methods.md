Type: <>c__DisplayClass_DynamicClouds


	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_DynamicClouds
	System.Void OriginalLambdaBody(ProjectM.TakeDamageInSun& takeDamageInSun, Unity.Transforms.Translation& translation)
		ulong local4 = 0
		ProjectM.ModifiableBool alwaysInSun = takeDamageInSun.AlwaysInSun
		ulong local6 = 0

		System.Boolean boolean = ProjectM.ModifiableBool.op_Implicit(alwaysInSun) //(ModifiableBool e)

		if (boolean == False)

		    if (takeDamageInSun.IsInSun != boolean)
		          = translation.
		        ulong local8 = 0

		        [instruction error - managed method being called is null]
		          = this.
		          = boolean.

		        alwaysInSun..ctor(local4, local8) //(Vector3 origin, Vector3 direction)

		        System.Boolean boolean2 = .Raycast(local4, local8) //(Ray ray, Single& enter)

		        if (boolean2 != False)

		            [instruction error - managed method being called is null]
		              = boolean2.

		            [instruction error - managed method being called is null]
		              = boolean2.
		              =  * .
		              =  * .
		            ProjectM.CheckInSunSystem <>4__this = this.<>4__this
		            CloudManager _CloudManager = <>4__this._CloudManager
		            System.Single local16 =  * _CloudManager.CloudLayer1Size
		            System.Single local18 =  * _CloudManager.CloudLayer1Size

		            Unity.Mathematics.float2 float2 = Unity.Mathematics.math.floor()
		            ProjectM.CheckInSunSystem <>4__this2 = this.<>4__this
		            CloudManager _CloudManager2 = <>4__this2._CloudManager
		            System.Single local22 =  * _CloudManager2.CloudLayer2Size
		            System.Single local24 =  * _CloudManager2.CloudLayer2Size
		            local16 = local22

		            Unity.Mathematics.float2 float22 = Unity.Mathematics.math.floor()
		            ProjectM.CheckInSunSystem <>4__this3 = this.<>4__this
		            CloudManager _CloudManager3 = <>4__this3._CloudManager
		            UnityEngine.Texture2D movingCloudTexture = _CloudManager3.MovingCloudTexture
		            ulong local29 = 0

		            UnityEngine.Color pixelBilinear = .GetPixelBilinear()
		            ProjectM.CheckInSunSystem <>4__this4 = this.<>4__this
		            CloudManager _CloudManager4 = <>4__this4._CloudManager
		            UnityEngine.Texture2D movingCloudTexture2 = _CloudManager4.MovingCloudTexture
		            local18 = local24
		            local16 = local22

		            UnityEngine.Color pixelBilinear2 = .GetPixelBilinear(2.200000047683716, local16) //(Single u, Single v)

		            [instruction error - managed method being called is null]

		            System.Boolean isNaN = System.Single.IsNaN(0.5) //(Single f)

		            if (isNaN == False)
		            endif
                    

		            System.Boolean isNaN2 = System.Single.IsNaN(0x3F800000) //(Single f)

		            if (isNaN2 != False)
                        goto INSN_182A7EF8E
                    endif

		            if (local6 <= 0x3F800000)
                        goto INSN_182A7EF91
                    endif

		            INSN_182A7EF8E:

		            INSN_182A7EF91:

		            System.Single single = Unity.Mathematics.math.saturate(3) //(Single x)
		            takeDamageInSun.SunIntensity = single
		            takeDamageInSun.IsInSun = isNaN2
		        endif
                
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_DynamicClouds
	System.Void ReadFromDisplayClass(ProjectM.CheckInSunSystem/<>c__DisplayClass9_2& displayClass)
		  = displayClass.
		UnityEngine.Plane floorPlane = displayClass.floorPlane
		this. = 
		this.floorPlane = floorPlane
		this.<>4__this = 0
		Unity.Mathematics.double2 windVector = displayClass.windVector
		this.windVector = windVector
		this.dayNightCycle = 0
		this.dayNightCycle.DayNightCycleStartTime = 0
		this.dayNightCycle.MorningMoodTransitionDurationBeforeSunrise = 0
		this.dayNightCycle.MorningShadowTransitionDurationBeforeSunrise = 0
		this.dayNightCycle.DurationBeforeSunDamageAfterSunrise = 0
		this.dayNightCycle.BloodMoonFrequency_Min = 0
		this.dayNightCycle.DayTimeSpan = 0
		this.dayNightCycle.AmbientBiome = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_DynamicClouds
	System.Void WriteToDisplayClass(ProjectM.CheckInSunSystem/<>c__DisplayClass9_2& displayClass)
		  = this.
		UnityEngine.Plane floorPlane = this.floorPlane
		displayClass. = 
		displayClass.floorPlane = floorPlane
		ProjectM.CheckInSunSystem <>4__this = this.<>4__this
		displayClass.CS$<>8__locals2.<>4__this = <>4__this
		Unity.Mathematics.double2 windVector = this.windVector
		System.Single dayNightCycleStartTime = this.dayNightCycle.DayNightCycleStartTime
		displayClass.windVector = windVector
		ProjectM.DayNightCycle dayNightCycle = this.dayNightCycle
		displayClass.CS$<>8__locals2.dayNightCycle = dayNightCycle
		System.Single morningMoodTransitionDurationBeforeSunrise = this.dayNightCycle.MorningMoodTransitionDurationBeforeSunrise
		displayClass.CS$<>8__locals2.dayNightCycle.DayNightCycleStartTime = dayNightCycleStartTime
		System.Single morningShadowTransitionDurationBeforeSunrise = this.dayNightCycle.MorningShadowTransitionDurationBeforeSunrise
		displayClass.CS$<>8__locals2.dayNightCycle.MorningMoodTransitionDurationBeforeSunrise = morningMoodTransitionDurationBeforeSunrise
		System.Single durationBeforeSunDamageAfterSunrise = this.dayNightCycle.DurationBeforeSunDamageAfterSunrise
		displayClass.CS$<>8__locals2.dayNightCycle.MorningShadowTransitionDurationBeforeSunrise = morningShadowTransitionDurationBeforeSunrise
		System.Int32 bloodMoonFrequency_Min = this.dayNightCycle.BloodMoonFrequency_Min
		displayClass.CS$<>8__locals2.dayNightCycle.DurationBeforeSunDamageAfterSunrise = durationBeforeSunDamageAfterSunrise
		ProjectM.DayTimeSpan dayTimeSpan = this.dayNightCycle.DayTimeSpan
		displayClass.CS$<>8__locals2.dayNightCycle.BloodMoonFrequency_Min = bloodMoonFrequency_Min
		System.Int32 ambientBiome = this.dayNightCycle.AmbientBiome
		displayClass.CS$<>8__locals2.dayNightCycle.DayTimeSpan = dayTimeSpan
		displayClass.CS$<>8__locals2.dayNightCycle.AmbientBiome = ambientBiome
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_DynamicClouds
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_DynamicClouds/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_DynamicClouds
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_DynamicClouds/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.TakeDamageInSun takeDamageInSun = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(takeDamageInSun, translation) //(TakeDamageInSun& takeDamageInSun, Translation& translation)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_DynamicClouds
	System.Void ScheduleTimeInitialize(ProjectM.CheckInSunSystem componentSystem, ProjectM.CheckInSunSystem/<>c__DisplayClass9_2& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CheckInSunSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass9_2& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_DynamicClouds
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_DynamicClouds <>c__DisplayClass_DynamicClouds = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_DynamicClouds>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_DynamicClouds>()
		return


