Type: ServantConversionHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantConversionHelper
	static System.Single GetServantMaxHealth(System.Single totalPower, ProjectM.ServantPowerData& powerData, ProjectM.CurveCollection& curveCollection)
		System.Single local4 = totalPower / 1000

		System.Single single = powerData.Evaluate()

		System.Single single2 = UnityEngine.Mathf.Clamp01(single) //(Single value)
		single2 = local9
		return single2



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantConversionHelper
	static System.Single GetServantDamage(System.Single totalPower, ProjectM.ServantPowerData& powerData, ProjectM.CurveCollection& curveCollection)
		System.Single local4 = totalPower / 1000

		System.Single single = powerData.Evaluate()

		System.Single single2 = UnityEngine.Mathf.Clamp01(single) //(Single value)
		single2 = local9
		return single2



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantConversionHelper
	static System.Int32 GetPowerFromGear(System.Single gearLevel, System.Single proficiency)
		System.Single local2 = gearLevel * 9

		System.Int32 int32 = UnityEngine.Mathf.RoundToInt(local2) //(Single f)
		return int32



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantConversionHelper
	static System.Void GetRandomizedConvertedStats(System.Single bloodQuality, Unity.Mathematics.Random randomHelper, System.Int32& lowPower, System.Int32& highPower, System.Int32& lowProficiency, System.Int32& highProficeny, System.Int32& randomizePower, System.Int32& randomizeProficiency)
		System.UInt32 local8 = randomHelper.state

		if (constant1 == 0)
		endif
        
		System.Single local10 = bloodQuality / 150
		System.Single local11 = bloodQuality / 90
		lowPower.m_value = 
		highPower.m_value = 
		System.Single local13 = local10 / 500
		System.Single local14 = local13 * 100
		System.Single local15 = local12 / 500
		System.Single local16 = local15 * 100
		return


