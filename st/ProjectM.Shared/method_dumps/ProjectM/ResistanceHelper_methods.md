Type: ResistanceHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.ResistanceHelper
	static System.Single GetSunExposeTimeReductionFactor(ProjectM.ModifiableInt sunResistance, ProjectM.ResistanceData resistanceData)
		System.UInt16 _Identifier = sunResistance._Identifier

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.ResistanceHelper
	static System.Single GetDamageReductionVsFire(ProjectM.ModifiableInt fireResistance, ProjectM.ResistanceData resistanceData)
		System.UInt16 _Identifier = fireResistance._Identifier

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (_Identifier == constant3)
		endif
        

		[instruction error - managed method being called is null]
		ulong local7 = 0

		if (_Identifier != constant4)
            goto INSN_181213684
        endif

		if (local7 > 1)
            goto INSN_181213684
        endif

		INSN_181213684:
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.ResistanceHelper
	static System.Single GetDamageReductionVsHoly(ProjectM.ModifiableInt holyResistance, ProjectM.ResistanceData resistanceData)
		System.UInt16 _Identifier = holyResistance._Identifier

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (_Identifier == constant3)
		endif
        

		[instruction error - managed method being called is null]
		ulong local6 = 0

		if (_Identifier != constant4)
            goto INSN_1812137A5
        endif

		if (local6 > 1)
            goto INSN_1812137A5
        endif

		INSN_1812137A5:
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.ResistanceHelper
	static System.Single GetDamageReductionVsGarlic(ProjectM.ModifiableInt garlicResistance, ProjectM.ResistanceData resistanceData)
		System.UInt16 _Identifier = garlicResistance._Identifier

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (_Identifier == constant4)
		endif
        

		[instruction error - managed method being called is null]
		ulong local6 = 0

		if (_Identifier != constant5)
            goto INSN_181213717
        endif

		if (local6 > 1)
            goto INSN_181213717
        endif

		INSN_181213717:
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.ResistanceHelper
	static System.Single GetDamageReductionVsSilver(ProjectM.ModifiableInt silverResistance, ProjectM.ResistanceData resistanceData)
		System.UInt16 _Identifier = silverResistance._Identifier

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (_Identifier == constant3)
		endif
        

		[instruction error - managed method being called is null]
		ulong local7 = 0

		if (_Identifier != constant4)
            goto INSN_181213838
        endif

		if (local7 > 1)
            goto INSN_181213838
        endif

		INSN_181213838:
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.ResistanceHelper
	static System.Single GetSilverCarryStackValueAbsorbed(ProjectM.ModifiableInt silverResistance, ProjectM.ResistanceData resistanceData)
		System.UInt16 _Identifier = silverResistance._Identifier

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.ResistanceHelper
	static System.Single GetDamageAbsorbVsRadialHoly(ProjectM.ModifiableInt holyResistance, ProjectM.ResistanceData resistanceData)
		System.UInt16 _Identifier = holyResistance._Identifier

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.ResistanceHelper
	static System.Single GetGarlicExposureTimeModifier(ProjectM.ModifiableInt garlicResistance, ProjectM.ResistanceData resistanceData)
		System.UInt16 _Identifier = garlicResistance._Identifier

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.ResistanceHelper
	static System.Single GetGarlicReducedMaxStacks(ProjectM.ModifiableInt garlicResistance, ProjectM.ResistanceData resistanceData)
		System.UInt16 _Identifier = garlicResistance._Identifier

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (_Identifier == constant4)
		endif
        

		[instruction error - managed method being called is null]
		ulong local6 = 0

		if (_Identifier != constant5)
            goto INSN_181213917
        endif

		if (local6 > 99)
            goto INSN_181213917
        endif

		INSN_181213917:
		return 99



	Generated Pseudocode:

	Declaring Type: ProjectM.ResistanceHelper
	static System.Single GetIgniteExtinguishChance(ProjectM.ModifiableInt fireResistance, ProjectM.ResistanceData resistanceData)
		System.UInt16 _Identifier = fireResistance._Identifier

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.ResistanceHelper
	static System.String GetTooltip(ProjectM.ResistanceHelper/ResistanceType resistanceType, ProjectM.ModifiableInt rating, StunLocalization.LocalizationKey key, ProjectM.ResistanceData resistanceData)
		System.Int32 local4 = resistanceType.value__
		ulong local5 = 0

		.SetSimple()

		if (local4 != 0)

		    if (local4 != 0)

		        if (local4 != 0)

		            if (local4 != 0)

		                if (local4 == 1)
		                    System.Single fireResistance_DamageReductionPerRating = resistanceData.FireResistance_DamageReductionPerRating
		                    System.UInt16 _Identifier = rating._Identifier

		                    [instruction error - managed method being called is null]
		                    StunLocalization.LocalizedKeyValue[] local11 = new StunLocalization.LocalizedKeyValue[local4]
		                    System.Single local13 =  * 100

		                    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		                    local11[0] = constant23
		                    local11[0] = local16
		                    local11[0] = local17
		                    local11[0] = local18
		                else
		                    System.UInt16 _Identifier2 = rating._Identifier
		                    System.Single fireResistance_DamageReductionPerRating2 = resistanceData.FireResistance_DamageReductionPerRating

		                    [instruction error - managed method being called is null]
		                    System.Single local23 =  * resistanceData.SilverResistance_DamageReductionPerRating

		                    [instruction error - managed method being called is null]

		                    if (_Identifier2 == constant27)

		                        if (local23 > 1)
		                        endif
                                
		                    endif
                            

		                    [instruction error - managed method being called is null]
		                    ulong local25 = 0

		                    if (_Identifier2 != constant28)
                                goto INSN_181213C3A
                            endif

		                    if (local25 <= local23)
                                goto INSN_181213C3D
                            endif

		                    INSN_181213C3A:
		                    ulong local26 = 0

		                    INSN_181213C3D:
		                    System.UInt16 _Identifier3 = rating._Identifier

		                    [instruction error - managed method being called is null]
		                    System.Int64 local29 = 2
		                    StunLocalization.LocalizedKeyValue[] local30 = new StunLocalization.LocalizedKeyValue[2]
		                    System.Single local31 = local26 * 100

		                    StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		                    local30[0] = constant34
		                    local30[0] = local35
		                    System.String format = localizedKeyValue2.FloatValue.Format
		                    local30[0] = format
		                    local30[0] = local37
		                      = format * .

		                    StunLocalization.LocalizedKeyValue localizedKeyValue3 = StunLocalization.LocalizedKeyValue.Create()
		                else
		                    System.UInt16 _Identifier4 = rating._Identifier

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]

		                    if (_Identifier4 == constant40)
		                    endif
                            

		                    [instruction error - managed method being called is null]
		                    ulong local44 = 0

		                    if (_Identifier4 != constant41)
                                goto INSN_181213D6A
                            endif

		                    if (local44 <= 0x3F800000)
                                goto INSN_181213D6D
                            endif

		                    INSN_181213D6A:
		                    ulong local45 = 0

		                    INSN_181213D6D:
		                    System.UInt16 _Identifier5 = rating._Identifier

		                    [instruction error - managed method being called is null]
		                    System.Int64 local48 = 2
		                    StunLocalization.LocalizedKeyValue[] local49 = new StunLocalization.LocalizedKeyValue[2]
		                    System.Single local50 = local45 * 100

		                    StunLocalization.LocalizedKeyValue localizedKeyValue4 = StunLocalization.LocalizedKeyValue.Create()
		                    local49[0] = constant47
		                    local49[0] = local54
		                    local49[0] = local55
		                    local49[0] = local56
		                      = local50 * .

		                    StunLocalization.LocalizedKeyValue localizedKeyValue5 = StunLocalization.LocalizedKeyValue.Create()
		                else
		                    System.UInt16 _Identifier6 = rating._Identifier

		                    [instruction error - managed method being called is null]
		                    System.Single local62 =  * resistanceData.GarlicResistance_DamageReductionPerRating

		                    [instruction error - managed method being called is null]

		                    if (_Identifier6 == constant53)

		                        if (local62 > 1)
		                        endif
                                
		                    endif
                            

		                    [instruction error - managed method being called is null]
		                    ulong local64 = 0

		                    if (_Identifier6 != constant54)
                                goto INSN_181213E97
                            endif

		                    if (local64 <= local62)
                                goto INSN_181213E9A
                            endif

		                    INSN_181213E97:

		                    INSN_181213E9A:
		                    System.UInt16 _Identifier7 = rating._Identifier

		                    [instruction error - managed method being called is null]
		                    System.UInt16 _Identifier8 = rating._Identifier
		                    System.Single local70 =  * resistanceData.GarlicResistance_IncreasedExposureFactorPerRating

		                    [instruction error - managed method being called is null]
		                    System.Single local72 =  * resistanceData.GarlicResistance_ReduceMaxStacksPerRating
		                    local62 = local72

		                    [instruction error - managed method being called is null]

		                    if (_Identifier8 != constant58)
                                goto INSN_181213F0F
                            endif

		                    if (local72 <= 0x42C60000)
                                goto INSN_181213F13
                            endif

		                    INSN_181213F0F:

		                    INSN_181213F13:

		                    [instruction error - managed method being called is null]

		                    if (_Identifier8 != constant59)
                                goto INSN_181213F28
                            endif

		                    if (local64 <= 0x42C60000)
                                goto INSN_181213F2C
                            endif

		                    INSN_181213F28:

		                    INSN_181213F2C:
		                    System.Int64 local75 = 3
		                    StunLocalization.LocalizedKeyValue[] local76 = new StunLocalization.LocalizedKeyValue[3]

		                    StunLocalization.LocalizedKeyValue localizedKeyValue6 = StunLocalization.LocalizedKeyValue.Create()
		                    local76[0] = constant66
		                    local76[0] = local80
		                    local76[0] = local81
		                    local76[0] = local82

		                    StunLocalization.LocalizedKeyValue localizedKeyValue7 = StunLocalization.LocalizedKeyValue.Create()
		                    local76[8] = constant70
		                    local76[8] = local86
		                    local76[8] = local87
		                    local76[8] = local88
		                    System.Int64 local89 = 100
		                    local89 -= localizedKeyValue7

		                    StunLocalization.LocalizedKeyValue localizedKeyValue8 = StunLocalization.LocalizedKeyValue.Create()
		                else
		                    System.UInt16 _Identifier9 = rating._Identifier
		                    System.Single fireResistance_DamageReductionPerRating3 = resistanceData.FireResistance_DamageReductionPerRating

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]

		                    if (_Identifier9 == constant77)
		                    endif
                            

		                    [instruction error - managed method being called is null]
		                    ulong local97 = 0

		                    if (_Identifier9 != constant78)
                                goto INSN_181214090
                            endif

		                    if (local97 <= 0x3F800000)
                                goto INSN_181214093
                            endif

		                    INSN_181214090:
		                    ulong local98 = 0

		                    INSN_181214093:
		                    System.UInt16 _Identifier10 = rating._Identifier

		                    [instruction error - managed method being called is null]
		                    System.Int64 local101 = 2
		                    StunLocalization.LocalizedKeyValue[] local102 = new StunLocalization.LocalizedKeyValue[2]

		                    StunLocalization.LocalizedKeyValue localizedKeyValue9 = StunLocalization.LocalizedKeyValue.Create()
		                    local102[0] = constant85
		                    local102[0] = local106
		                    local102[0] = local107
		                    local102[0] = local108
		                      = local98 * .

		                    StunLocalization.LocalizedKeyValue localizedKeyValue10 = StunLocalization.LocalizedKeyValue.Create()
		                endif
                        
		            endif
                    
		            local102[8] = constant90
		            local102[8] = local112
		            local102[8] = local113
		            local102[8] = local114
		        endif
                

		        [instruction error - managed method being called is null]
		    endif
            
		    return local5
		    throw new System.NullReferenceException()


