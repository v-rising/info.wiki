Type: StationMenuHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.StationMenuHelper
	static System.Void FillBonusData(ProjectM.UI.CastleFloorsLocalizationKeys castleFloorsLocalizationKeys, Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> bonuses, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> stationBonusLookupMap, ProjectM.ManagedDataRegistry managedDataRegistry, ProjectM.CastleWorkstation castleWorkstation, System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data> bonusDatas, System.Boolean hasBloodSource)
		ulong local7 = 0
		ulong local10 = 0

		System.Int32 length = bonuses.Length

		if (length > 0)

		    ProjectM.StationBonusBuffer item = bonuses.Item
		    ProjectM.PrefabGUID local13 = item.StationBonusGuid

		    System.Boolean boolean = stationBonusLookupMap.TryGetValue()

		    if (boolean != False)

		        System.Boolean boolean2 = stationBonusLookupMap.TryGet<ProjectM.ManagedStationBonusData>(local13, local7) //(PrefabGUID prefabGUID, T& component)

		        if (boolean2 != False)

		            if ( != 0)

		                if ( != 0)

		                    if ( != 0)

		                        if (stationBonusLookupMap == 1)
		                        else
		                        else
		                        else
		                        endif
                                

		                        ProjectM.UI.GameplayHelper.TryGetCastleFloorName()
		                        System.Int32 127 = 127
		                          = local7.
		                          = local7.
		                          = local7.
		                          = local7.
		                          = local7.
		                          = local7.
		                          = local7.
		                          = local7.
		                          = local7.

		                        stationBonusLookupMap.Add(local7) //(T item)
		                    endif
                            
		                    local10 += 1

		                    System.Int32 length2 = bonuses.Length
		                endif
                        
		                return
		                throw new System.NullReferenceException()


