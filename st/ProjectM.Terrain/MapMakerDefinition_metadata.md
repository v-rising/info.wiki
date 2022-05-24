Type: ProjectM.Terrain.MapMaker.MapMakerDefinition:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:

	Nested Types:
		ProjectM.Terrain.MapMaker.MapMakerDefinition/ZoneArray
		ProjectM.Terrain.MapMaker.MapMakerDefinition/Biome
		ProjectM.Terrain.MapMaker.MapMakerDefinition/Output
		ProjectM.Terrain.MapMaker.MapMakerDefinition/DownsampleZoneBitsJob
		ProjectM.Terrain.MapMaker.MapMakerDefinition/ConverToBitmaskJob
		ProjectM.Terrain.MapMaker.MapMakerDefinition/RevealZonesJob
		ProjectM.Terrain.MapMaker.MapMakerDefinition/CountJob
		ProjectM.Terrain.MapMaker.MapMakerDefinition/<>c__DisplayClass43_0
		ProjectM.Terrain.MapMaker.MapMakerDefinition/<>c__DisplayClass44_0

	Field: FinalMapTexture
		Type: UnityEngine.Texture2D
		Offset in Defining Type: 0x18
		Has Default: False

	Field: FinalZoneTexture
		Type: UnityEngine.Texture2D
		Offset in Defining Type: 0x20
		Has Default: False

	Field: FinalRevealZonesMask
		Type: ProjectM.MapZoneMaskAsset
		Offset in Defining Type: 0x28
		Has Default: False

	Field: BakedPolygonData
		Type: BakedBiomePolygonAsset
		Offset in Defining Type: 0x30
		Has Default: False

	Field: MapTexture
		Type: UnityEngine.Texture2D
		Offset in Defining Type: 0x38
		Has Default: False

	Field: MapHeightTexture
		Type: UnityEngine.Texture2D
		Offset in Defining Type: 0x40
		Has Default: False

	Field: MapSurfacesTexture
		Type: UnityEngine.Texture2D
		Offset in Defining Type: 0x48
		Has Default: False

	Field: MapRoadsTexture
		Type: UnityEngine.Texture2D
		Offset in Defining Type: 0x50
		Has Default: False

	Field: CustomZonesTexture
		Type: UnityEngine.Texture2D
		Offset in Defining Type: 0x58
		Has Default: False

	Field: Zones
		Type: ProjectM.Terrain.MapMaker.MapMakerDefinition/ZoneArray
		Offset in Defining Type: 0x60
		Has Default: False

	Field: BackgroundTexture
		Type: UnityEngine.Texture2D
		Offset in Defining Type: 0x68
		Has Default: False

	Field: PaperTexture
		Type: UnityEngine.Texture2D
		Offset in Defining Type: 0x70
		Has Default: False

	Field: ScaleTexture
		Type: UnityEngine.Texture2D
		Offset in Defining Type: 0x78
		Has Default: False

	Field: HeightGradient
		Type: UnityEngine.Gradient
		Offset in Defining Type: 0x80
		Has Default: False

	Field: Shader
		Type: UnityEngine.ComputeShader
		Offset in Defining Type: 0x88
		Has Default: False

	Field: IsCave
		Type: System.Boolean
		Offset in Defining Type: 0x90
		Has Default: False

	Field: Collision_Color
		Type: UnityEngine.Color
		Offset in Defining Type: 0x94
		Has Default: False

	Field: Road_Color
		Type: UnityEngine.Color
		Offset in Defining Type: 0xA4
		Has Default: False

	Field: Water_Color
		Type: UnityEngine.Color
		Offset in Defining Type: 0xB4
		Has Default: False

	Field: Abyss_Color
		Type: UnityEngine.Color
		Offset in Defining Type: 0xC4
		Has Default: False

	Field: Road_BlurQuality
		Type: System.Single
		Offset in Defining Type: 0xD4
		Has Default: False

	Field: Road_BlurSize
		Type: System.Single
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: Road_BlurDirection
		Type: System.Single
		Offset in Defining Type: 0xDC
		Has Default: False

	Field: Road_OutlineColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: Road_OutlineWidth
		Type: System.Single
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: Abyss_HorizontalBlurQuality
		Type: System.Single
		Offset in Defining Type: 0xF4
		Has Default: False

	Field: Abyss_HorizontalBlurSize
		Type: System.Single
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: Abyss_BlurQuality
		Type: System.Single
		Offset in Defining Type: 0xFC
		Has Default: False

	Field: Abyss_BlurSize
		Type: System.Single
		Offset in Defining Type: 0x100
		Has Default: False

	Field: Abyss_OutlineColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x104
		Has Default: False

	Field: Abyss_OutlineWidth
		Type: System.Single
		Offset in Defining Type: 0x114
		Has Default: False

	Field: FXAA_Threshold
		Type: System.Single
		Offset in Defining Type: 0x118
		Has Default: False

	Field: FXAA_RelativeThreshold
		Type: System.Single
		Offset in Defining Type: 0x11C
		Has Default: False

	Field: Reveal_Downsample
		Type: System.Int32
		Offset in Defining Type: 0x120
		Has Default: False

	Field: Reveal_BlurSigma
		Type: System.Int32
		Offset in Defining Type: 0x124
		Has Default: False

	Field: RevealedZonesTest
		Type: System.Int32[]
		Offset in Defining Type: 0x128
		Has Default: False

	Method: CreateRenderTexture:
		Accessibility: Private
		Return Type: UnityEngine.RenderTexture
		File Offset 0x01107220
		Ram Offset 0x181107e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: width
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: height
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: renderTextures
			Type: System.Collections.Generic.List`1<UnityEngine.RenderTexture>
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011081E0
		Ram Offset 0x181108de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: outputTexture
			Type: UnityEngine.Texture2D
			Default Value: 
	Method: CreateBiomeGradientArray:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01106FE0
		Ram Offset 0x181107be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gradientWidth
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: gradientHeight
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: biomeGradients
			Type: UnityEngine.Texture2DArray
			Default Value: 
	Method: CreateBiomeBuffers:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01106AC0
		Ram Offset 0x1811076c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: biomeBuffer
			Type: UnityEngine.ComputeBuffer
			Default Value: 
		Parameter 1:
			Name: biomeIndexBuffer
			Type: UnityEngine.ComputeBuffer
			Default Value: 
		Parameter 2:
			Name: oceanColorBuffer
			Type: UnityEngine.ComputeBuffer
			Default Value: 
	Method: PerformBlur:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x011084F0
		Ram Offset 0x1811090f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: UnityEngine.Texture
			Default Value: 
		Parameter 1:
			Name: output
			Type: UnityEngine.RenderTexture
			Default Value: 
		Parameter 2:
			Name: directions
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: quality
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: size
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: textureDimensions
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: End:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01108200
		Ram Offset 0x181108e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputRenderTexture
			Type: UnityEngine.RenderTexture
			Default Value: 
		Parameter 1:
			Name: renderTextures
			Type: System.Collections.Generic.List`1<UnityEngine.RenderTexture>
			Default Value: 
		Parameter 2:
			Name: linear
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: outputTexture
			Type: UnityEngine.Texture2D
			Default Value: 
	Method: CreateZonesTexture:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01107A70
		Ram Offset 0x181108670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: outputTexture
			Type: UnityEngine.Texture2D
			Default Value: 
		Parameter 1:
			Name: finalZoneIds
			Type: System.Byte[]
			Default Value: 
	Method: CreateRevealTexture:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011072F0
		Ram Offset 0x181107ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: zonesIds
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: width
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: height
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: mapZoneMask
			Type: ProjectM.MapZoneMaskAsset
			Default Value: 
	Method: TestRevealZones:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01108740
		Ram Offset 0x181109340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: zoneMask
			Type: Unity.Mathematics.int4[]
			Default Value: 
		Parameter 1:
			Name: zoneMaskWidth
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: zoneMaskHeight
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: outputTexture
			Type: UnityEngine.Texture2D
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01108EF0
		Ram Offset 0x181109af0
		Virtual Method Slot: 65535

	Method: <End>g__toTexture2D|43_0:
		Accessibility: Private
		Return Type: UnityEngine.Texture2D
		File Offset 0x01108D30
		Ram Offset 0x181109930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rTex
			Type: UnityEngine.RenderTexture
			Default Value: 
		Parameter 1:
			Name: 
			Type: ProjectM.Terrain.MapMaker.MapMakerDefinition/<>c__DisplayClass43_0
			Default Value: 
	Method: <CreateZonesTexture>g__TryGetZoneIdFromColor|44_0:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01108C90
		Ram Offset 0x181109890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: color
			Type: UnityEngine.Color32
			Default Value: 
		Parameter 1:
			Name: id
			Type: System.Byte
			Default Value: 
		Parameter 2:
			Name: 
			Type: ProjectM.Terrain.MapMaker.MapMakerDefinition/<>c__DisplayClass44_0
			Default Value: 