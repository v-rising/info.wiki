Type: EntityTypeModifiers


	Generated Pseudocode:

	Declaring Type: ProjectM.EntityTypeModifiers
	static ProjectM.EntityTypeModifiers get_Default()
		ulong local0 = 0
		il2cppMethodInfo. = constant1
		il2cppMethodInfo. = constant2
		il2cppMethodInfo. = local0
		il2cppMethodInfo. = constant1
		il2cppMethodInfo. = constant2
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityTypeModifiers
	System.Single GetModifier(ProjectM.EntityCategory targetEntityCategory, System.Single attackLevel)

		if (targetEntityCategory != 0)

		    if (targetEntityCategory != 0)

		        if (targetEntityCategory == 1)

		            if (targetEntityCategory != 0)

		                if (targetEntityCategory != 0)

		                    if (targetEntityCategory != 0)

		                        if (targetEntityCategory != 0)

		                            if (targetEntityCategory == 1)
		                                System.Single siegeAltar = this.SiegeAltar
		                                return siegeAltar
		                            endif
                                    
		                            System.Single stoneStructure = this.StoneStructure
		                            return stoneStructure
		                        endif
                                
		                        System.Single fortifiedStructure = this.FortifiedStructure
		                        return fortifiedStructure
		                    endif
                            
		                    System.Single reinforcedStructure = this.ReinforcedStructure
		                    return reinforcedStructure
		                endif
                        
		                System.Single basicStructure = this.BasicStructure
		                return basicStructure
		            endif
                    

		            if (attackLevel < )
		                ulong local8 = 0
		                return local8
		            endif
                    

		            if (targetEntityCategory <= 6)
		                targetEntityCategory += constant6
		                return constant7
		                System.Single undead = this.Undead
		                return undead
		                System.Single demon = this.Demon
		                return demon
		                System.Single mechanical = this.Mechanical
		                return mechanical
		                System.Single beast = this.Beast
		                return beast
		                System.Single castleObject = this.CastleObject
		                return castleObject
		                System.Single playerVampire = this.PlayerVampire
		                return playerVampire
		            endif
                    
		            return constant8



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityTypeModifiers
	System.Single GetMaterialModifier(ProjectM.EntityCategory targetEntityCategory)

		if (targetEntityCategory <= 8)
		    targetEntityCategory += constant2
		    System.Single wood = this.Wood
		    return wood
		    System.Single minerals = this.Minerals
		    return minerals
		    System.Single vegetation = this.Vegetation
		    return vegetation
		    System.Single lightArmor = this.LightArmor
		    return lightArmor
		    System.Single vBlood = this.VBlood
		    return vBlood
		    System.Single magic = this.Magic
		    return magic
		    System.Single explosives = this.Explosives
		    return explosives
		    System.Single massiveResource = this.MassiveResource
		    return massiveResource
		endif
        
		return constant3


