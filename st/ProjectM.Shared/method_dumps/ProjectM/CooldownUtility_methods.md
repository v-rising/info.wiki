Type: CooldownUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.CooldownUtility
	static System.Single ResetCooldown(ProjectM.AbilityCooldownData& cooldownData, ProjectM.AbilityCooldownState& cooldownState, Unity.Mathematics.Random random, System.Double serverTime, System.Single modifier)
		System.Single minCooldown = cooldownData.MinCooldown
		ulong local6 = 0
		System.Single maxCooldown = cooldownData.MaxCooldown
		  = maxCooldown * .
		minCooldown = maxCooldown

		cooldownState.SetCooldown(minCooldown, serverTime) //(Single cooldown, Double serverTime)
		return maxCooldown


