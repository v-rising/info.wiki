Type: AbilityChargesState


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityChargesState
	System.Single GetCurrentChargeTime()
		System.Single chargeTime = this.ChargeTime

		System.Boolean isNaN = System.Single.IsNaN(chargeTime) //(Single f)
		ulong local4 = 0

		if (isNaN == False)

		    if (local4 <= chargeTime)
		    endif
            
		    return local4


