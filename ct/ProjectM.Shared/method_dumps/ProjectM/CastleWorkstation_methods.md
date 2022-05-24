Type: CastleWorkstation


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleWorkstation
	System.Single GetProgressSpeedMultiplier(Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> bonuses, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> stationBonusLookupMap, System.Boolean hasBloodSource)
		ulong local4 = 0
		ulong local5 = 0

		System.Int32 length = bonuses.Length

		if (length > 0)

		    ProjectM.StationBonusBuffer item = bonuses.Item
		    ProjectM.PrefabGUID local8 = item.StationBonusGuid

		    System.Boolean boolean = stationBonusLookupMap.TryGetValue(local8, local4) //(TKey key, TValue& item)

		    if (boolean != False)

		        if (local4 == 0)

		            if (local4 != 0)

		                if (local4 != 0)

		                    if (local4 != 0)

		                        if (local4 == 1)
		                        else
		                        else
		                        else
		                        endif
                                

		                        if (this.WorkstationLevel != constant19)
		                        endif
                                
		                        local5 += 1

		                        System.Int32 length2 = bonuses.Length
		                    endif
                            
		                    return constant7



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleWorkstation
	System.Boolean HasBloodEssence(Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> bonuses, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> stationBonusLookupMap, System.Boolean hasBloodSource)
		ulong local4 = 0
		ulong local5 = 0

		System.Int32 length = bonuses.Length

		if (length > 0)

		    ProjectM.StationBonusBuffer item = bonuses.Item
		    ProjectM.PrefabGUID local8 = item.StationBonusGuid

		    System.Boolean boolean = stationBonusLookupMap.TryGetValue(local8, local4) //(TKey key, TValue& item)

		    if (boolean != False)

		        if (local4 == 2)

		            if ( == 3)
		            endif
                    
		            local5 += 1

		            System.Int32 length2 = bonuses.Length
		        endif
                
		        return True



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleWorkstation
	System.Single GetResourceRequirementsMultiplier(Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> bonuses, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> stationBonusLookupMap, System.Boolean hasBloodSource)
		ulong local4 = 0
		ProjectM.WorkstationLevel workstationLevel = this.WorkstationLevel
		ulong local6 = 0

		System.Int32 length = bonuses.Length
		ulong local8 = 0

		if (length > 0)

		    ProjectM.StationBonusBuffer item = bonuses.Item
		    ProjectM.PrefabGUID local10 = item.StationBonusGuid

		    System.Boolean boolean = stationBonusLookupMap.TryGetValue(local10, local4) //(TKey key, TValue& item)

		    if (boolean != False)

		        if (local4 == 1)

		            if (local4 != 0)
		                local4 -= local4

		                if (local4 != 0)
		                    local4 -= local4

		                    if (local4 != 0)

		                        if (local4 == null)
		                        else
		                        else
		                        else
		                        endif
                                

		                        if (workstationLevel != constant20)
		                        endif
                                
		                        local6 += 1

		                        System.Int32 length2 = bonuses.Length

		                        UnityEngine.Debug.LogWarning("Resource Multiplier <= 0f !") //(Object message)
		                    endif
                            

		                    [instruction error - managed method being called is null]

		                    if (length != 0)
                                goto INSN_1827BC9A6
                            endif

		                    if (local8 > 0x3F800000)
                                goto INSN_1827BC9A6
                            endif

		                    INSN_1827BC9A6:
		                    return local8


