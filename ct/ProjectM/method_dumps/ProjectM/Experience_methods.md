Type: Experience


	Generated Pseudocode:

	Declaring Type: ProjectM.Experience
	System.Int32 GetAvailableProgressionPointsAtLevel(System.Int32 level)
		System.Int32 unlockedWisdomPoints = this.UnlockedWisdomPoints
		System.Int64 local3 = 1

		if (level > local3)
		    unlockedWisdomPoints += 4
		    local3 += 1
		    unlockedWisdomPoints += Math
		endwhile
        
		goto INSN_18225B791
        
		endif
    
		return unlockedWisdomPoints



	Generated Pseudocode:

	Declaring Type: ProjectM.Experience
	System.Void GetExperienceAndLevel(System.Int32& minXp, System.Int32& maxXp, System.Int32& level, ProjectM.CurveCollection curveLookup)
		System.Int64 local5 = 1
		level.m_value = local5

		System.Int32 expToNextLevel = this.GetExpToNextLevel()
		maxXp.m_value = expToNextLevel
		level.m_value = local5
		minXp.m_value = constant7
		 += 1

		System.Int32 expToNextLevel2 = this.GetExpToNextLevel()
		expToNextLevel2 += constant10
		local5 += 1
		maxXp.m_value = expToNextLevel2

		if (local5 > 200)
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Experience
	System.Void SetLevel(System.Int32 setLevel, ProjectM.CurveCollection curveLookup)
		System.Int64 local3 = 1

		System.Int32 expToNextLevel = this.GetExpToNextLevel()

		while (local3 != setLevel)
		    local3 += 1

		    System.Int32 expToNextLevel2 = this.GetExpToNextLevel()
		    expToNextLevel += expToNextLevel2

		    if (local3 > 200)
		    endwhile
            
		    this.Value = expToNextLevel
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Experience
	System.Int32 GetExperienceForLevel(System.Int32 getLevel, ProjectM.CurveCollection curveLookup)
		System.Int64 local3 = 1

		System.Int32 expToNextLevel = this.GetExpToNextLevel()

		while (local3 != getLevel)
		    local3 += 1

		    System.Int32 expToNextLevel2 = this.GetExpToNextLevel()
		    expToNextLevel += expToNextLevel2

		    if (local3 > 200)
		    endwhile
            
		    expToNextLevel2 = expToNextLevel
		    return expToNextLevel2



	Generated Pseudocode:

	Declaring Type: ProjectM.Experience
	System.Void GetExperienceAndLevel(System.Int32 value, System.Int32& minXp, System.Int32& maxXp, System.Int32& level, ProjectM.Experience/BREAK_TYPE returnType, ProjectM.CurveCollection curveLookup)
		System.Int64 local7 = 1

		System.Int32 expToNextLevel = this.GetExpToNextLevel()
		maxXp.m_value = expToNextLevel

		if (constant4 == 1)

		    if (local7 != value)
		    else

		        if (constant4 == 0)
		        endif
                
		        minXp.m_value = constant9
		        value += 1

		        System.Int32 expToNextLevel2 = this.GetExpToNextLevel()
		        expToNextLevel2 += constant12
		        local7 += 1
		        maxXp.m_value = expToNextLevel2

		        if (local7 > 200)
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Experience
	System.Int32 GetExpToNextLevel(System.Int32 level, ProjectM.CurveCollection curveLookup)
		System.Int32 maxProgressionLevel = this.MaxProgressionLevel
		if (level >= maxProgressionLevel) level = maxProgressionLevel

		System.Single single = .Evaluate()
		single = local7

		if (maxProgressionLevel != 1)
		    single = local7

		    if (maxProgressionLevel == 1)

		        if (maxProgressionLevel == 1)
                    goto INSN_18225B8FF
                endif
		    else
		        single = local7
		    endif
            
		    return maxProgressionLevel



	Generated Pseudocode:

	Declaring Type: ProjectM.Experience
	System.Void GainExperience(System.Int32 exp, System.Nullable`1<System.Int32> xpSourceLevel, EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity networkedSequence, Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation, Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> getRotation, ProjectM.Network.User user, System.Boolean debugProgression, ProjectM.CurveCollection curveCollection)


