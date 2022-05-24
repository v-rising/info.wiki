Type: SurfacePalette:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:

	Nested Types:
		SurfacePalette/TextureSize
		SurfacePalette/TextureSetting

	Field: BaseMapSetting
		Type: SurfacePalette/TextureSetting
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MaskMapSetting
		Type: SurfacePalette/TextureSetting
		Offset in Defining Type: 0x20
		Has Default: False

	Field: NormalMapSetting
		Type: SurfacePalette/TextureSetting
		Offset in Defining Type: 0x28
		Has Default: False

	Field: UvScale
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: BaseMapArray
		Type: UnityEngine.Texture2DArray
		Offset in Defining Type: 0x38
		Has Default: False

	Field: MaskMapArray
		Type: UnityEngine.Texture2DArray
		Offset in Defining Type: 0x40
		Has Default: False

	Field: NormalMapArray
		Type: UnityEngine.Texture2DArray
		Offset in Defining Type: 0x48
		Has Default: False

	Field: Surfaces
		Type: ProjectM.Terrain.ChunkSurface[]
		Offset in Defining Type: 0x50
		Has Default: False

	Field: EmptySurfaceBrush
		Type: ProjectM.WeakAssetReference`1<ProjectM.Terrain.ChunkSurfaceBrush>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: ConversionSettings
		Type: ProjectM.ConversionSettingsAsset
		Offset in Defining Type: 0x60
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011169E0
		Ram Offset 0x1811175e0
		Virtual Method Slot: 65535
