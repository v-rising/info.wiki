Type: HealUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.HealUtility
	static System.Single CalculateHealing(ProjectM.Health& targetHealth, ProjectM.UnitStats& healerUnitStats, ProjectM.HealUtility/DealHealingParameters& parameters, System.Single multiplier)
		System.UInt16 _Identifier = targetHealth.MaxHealth._Identifier

		[instruction error - managed method being called is null]
		System.Single healthPerSpellPower = parameters.HealthPerSpellPower
		System.Single local7 = multiplier * parameters.HealthPercent
		System.Single local8 = multiplier * parameters.HealthConstant
		ulong local9 = 0

		if (healthPerSpellPower > local9)
		    System.UInt16 _Identifier2 = healerUnitStats.SpellPower._Identifier

		    [instruction error - managed method being called is null]
		endif
        
		return local7


