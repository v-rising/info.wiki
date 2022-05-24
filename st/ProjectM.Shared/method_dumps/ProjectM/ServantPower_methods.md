Type: ServantPower


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPower
	System.Single GetTotalPower()
		System.Single gearLevel = this.GearLevel
		System.Single local3 = gearLevel * 9
		System.Single local4 = local3 * this.GearProfficiency

		System.Int32 int32 = UnityEngine.Mathf.RoundToInt(local4) //(Single f)
		int32 += constant1
		return local4


