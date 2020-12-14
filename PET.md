# PET Modality and import in Shanoir NG
PET data are supported and imported into Shanoir old for the Miccai PET Challenges 2016. Implementations could be found on the [shanoir challenges server](https://shanoir-challenges.irisa.fr/Shanoir/). Specifications could be found here: [Shanoir challenges spec](https://docs.google.com/spreadsheets/d/11K2_7ZsrCn2-0jjpxZqdKFf1TIrqdSoZ965XVWxbik4/edit#gid=0).

For Shanoir NG, changes need to be done in these levels to support the PET Modality and import:
## 1. Data model
### PET Protocol:
new fiels needed to be introduced here to support the PET Modality:
| Field                          | Dicom tag| Type | Unit | Required |  
|--------------------------------|--------|--------|--------|
| attenuationCorrectionMethod|  (0054, 1101)    |   x    |   x    |
| convolutionKernel|   x    |   x    |   x    |
| decayCorrection|   x    |   x    |   x    |
| decayFactor|        |   x    |   x    |
| dimensionX|  (0054, 1101)    |   x    |   x    |
| dimensionY|   x    |   x    |   x    |
| doseCalibrationFactor|   x    |   x    |   x    |
| energyWindowLowerLimit|        |   x    |   x    |
| energyWindowUpperLimit|  (0054, 1101)    |   x    |   x    |
| numberOfIterations|   x    |   x    |   x    |
| numberOfSlices|   x    |   x    |   x    |
| numberOfSubsets|        |   x    |   x    |
| radionuclideHalfLife|  (0054, 1101)    |   x    |   x    |
| radionuclideTotalDose|   x    |   x    |   x    |
| radiopharmaceuticalCode|   x    |   x    |   x    |
| randomsCorrectionMethod|        |   x    |   x    |
| randomsCorrectionMethod|        |   x    |   x    |
| randomsCorrectionMethod|        |   x    |   x    |

    /** (0018,1074) Radionuclide Total Dose in bq. */
	@Column(name = "RADIONUCLIDE_TOTAL_DOSE", nullable = true, updatable = true)
	private Integer radionuclideTotalDose;

	/** The unit of measure of the radionuclide total dose, must be in bq. */
	@CheckUnit(value = ShanoirRefConstants.REF_UNIT_OF_MEASURE.BQ)
	@ManyToOne
	@JoinColumn(name = "RADIONUCLIDE_TOTAL_DOSE_UNIT_OF_MEASURE_ID", referencedColumnName = "REF_UNIT_OF_MEASURE_ID")
	private RefUnitOfMeasure radionuclideTotalDoseUnitOfMeasure;
	
	/** (0028, 1053) Rescale Slope */
	@Column(name = "RESCALE_SLOPE", nullable = true, updatable = true)
	private Long rescaleSlope;
	
	/** (0028, 1054) Rescale Type */
	@Column(name = "RESCALE_TYPE", nullable = true, updatable = true)
	private String rescaleType;
	
	/** Radiopharmaceutical Code */
	@Column(name = "RADIOPHARMACEUTICAL_CODE", nullable = true, updatable = true)
	private String radiopharmaceuticalCode;
	
	/** (0018,1075) Radionuclide Half Life in sec. */
	@Column(name = "RADIONUCLIDE_HALF_LIFE", nullable = true, updatable = true)
	private Double radionuclideHalfLife;
	
	/** The unit of measure of the radionuclide half life, must be in sec. */
	@CheckUnit(value = ShanoirRefConstants.REF_UNIT_OF_MEASURE.SECOND)
	@ManyToOne
	@JoinColumn(name = "RADIONUCLIDE_HALF_LIFE_UNIT_OF_MEASURE_ID", referencedColumnName = "REF_UNIT_OF_MEASURE_ID")
	private RefUnitOfMeasure radionuclideHalfLifeUnitOfMeasure;
	
	/** Energy window lower limit in KeV. */
	@Column(name = "ENERGY_WINDOW_LOWER_LIMIT", nullable = true, updatable = true)
	private Integer energyWindowLowerLimit;
	
	/** The unit of measure of the energy window lower limit, must be in KeV. */
	@CheckUnit(value = ShanoirRefConstants.REF_UNIT_OF_MEASURE.KEV)
	@ManyToOne
	@JoinColumn(name = "ENERGY_WINDOW_LOWER_LIMIT_UNIT_OF_MEASURE_ID", referencedColumnName = "REF_UNIT_OF_MEASURE_ID")
	private RefUnitOfMeasure energyWindowLowerLimitUnitOfMeasure;
	
	/** Energy window upper limit in KeV. */
	@Column(name = "ENERGY_WINDOW_UPPER_LIMIT", nullable = true, updatable = true)
	private Integer energyWindowUpperLimit;
	
	/** The unit of measure of the energy window upper limit, must be in KeV. */
	@CheckUnit(value = ShanoirRefConstants.REF_UNIT_OF_MEASURE.KEV)
	@ManyToOne
	@JoinColumn(name = "ENERGY_WINDOW_UPPER_LIMIT_UNIT_OF_MEASURE_ID", referencedColumnName = "REF_UNIT_OF_MEASURE_ID")
	private RefUnitOfMeasure energyWindowUpperLimitUnitOfMeasure;
	
	/** (0054, 1321) Decay Factor */
	@Column(name = "DECAY_FACTOR", nullable = true, updatable = true)
	private Integer decayFactor;
	
	/** Dose calibration factor */
	@Column(name = "DOSE_CALIBRATION_FACTOR", nullable = true, updatable = true)
	private Integer doseCalibrationFactor;
	
	/** Scatter fraction factor */
	@Column(name = "SCATTER_FRACTION_FACTOR", nullable = true, updatable = true)
	private Integer scatterFractionFactor;
	
	/** (0054, 1103) Reconstruction Method */
	@Column(name = "RECONSTRUCTION_METHOD", nullable = true, updatable = true)
	private String reconstructionMethod;
	
	/** (0054, 1100) Randoms Correction Method */
	@Column(name = "RANDOM_CORRECTION_METHOD", nullable = true, updatable = true)
	private String randomsCorrectionMethod;
	
	/** (0054, 1102) Decay Correction */
	@Column(name = "DECAY_CORRECTION", nullable = true, updatable = true)
	private String decayCorrection;
	
	/** (0054, 1105) Scatter Correction Method */
	@Column(name = "SCATTER_CORRECTION_METHOD", nullable = true, updatable = true)
	private String scatterCorrectionMethod;
	
	/** (0054, 1101) Attenuation Correction Method */
	@Column(name = "ATTENUATION_CORRECTION_METHOD", nullable = true, updatable = true)
	private String attenuationCorrectionMethod;
	
	/** number of iterations */
	@Column(name = "NUMBER_OF_ITERATIONS", nullable = true, updatable = true)
	private String numberOfIterations;
	
	/** number of subsets */
	@Column(name = "NUMBER_OF_SUBSETS", nullable = true, updatable = true)
	private String numberOfSubsets;
	
	/** Convolution kernel */
	@Column(name = "CONVOLUTION_KERNEL", nullable = true, updatable = true)
	private String convolutionKernel;
	
	/** (0028, 0030) Pixel Spacing in X direction in mm. */
	@Column(name = "VOXEL_SIZE_X", nullable = false, updatable = true)
	private String voxelSizeX;
	
	/** (0028, 0030) Pixel Spacing in Y direction in mm. */
	@Column(name = "VOXEL_SIZE_Y", nullable = false, updatable = true)
	private String voxelSizeY;
	
	/** (0018, 0050) Slice Thickness in mm. */
	@Column(name = "VOXEL_SIZE_Z", nullable = false, updatable = true)
	private String voxelSizeZ;
	
	/** The unit of measure of voxel size X, must be in mm. */
	@CheckUnit(value = ShanoirRefConstants.REF_UNIT_OF_MEASURE.MILLIMETER)
	@ManyToOne
	@JoinColumn(name = "VOXEL_SIZE_X_UNIT_OF_MEASURE_ID", referencedColumnName = "REF_UNIT_OF_MEASURE_ID")
	private RefUnitOfMeasure voxelSizeXUnitOfMeasure;
	
	/** The unit of measure of voxel size Y, must be in mm. */
	@CheckUnit(value = ShanoirRefConstants.REF_UNIT_OF_MEASURE.MILLIMETER)
	@ManyToOne
	@JoinColumn(name = "VOXEL_SIZE_Y_UNIT_OF_MEASURE_ID", referencedColumnName = "REF_UNIT_OF_MEASURE_ID")
	private RefUnitOfMeasure voxelSizeYUnitOfMeasure;
	
	/** The unit of measure of voxel size Z, must be in mm. */
	@CheckUnit(value = ShanoirRefConstants.REF_UNIT_OF_MEASURE.MILLIMETER)
	@ManyToOne
	@JoinColumn(name = "VOXEL_SIZE_Z_UNIT_OF_MEASURE_ID", referencedColumnName = "REF_UNIT_OF_MEASURE_ID")
	private RefUnitOfMeasure voxelSizeZUnitOfMeasure;
	
	/** (0028, 0010) Rows */
	@Column(name = "DIMENSION_X", nullable = false, updatable = true)
	private Integer dimensionX;
	
	/** (0028, 0011) Columns */
	@Column(name = "DIMENSION_Y", nullable = false, updatable = true)
	private Integer dimensionY;
	
	/** (0054, 0081) Number of Slices */
	@Column(name = "NUMBER_OF_SLICES", nullable = false, updatable = true)
	private Integer numberOfSlices;
	
	/** (0054, 1001) Units */
	@Column(name = "UNITS", nullable = true, updatable = true)
	private String units;
### PET Dataset
Pet Dataset Data
Pet Dataset Metadata
### PET Dataset Acquisition
### PET Acquisition Equipment
### Coil
Add "whole-body" and "Other"
### Migration script

## 2. UI
### Import UI:
No longer need of specific studycard for PET Dataset. 

Required files about PET_Protocol needed to be checked and edited in a specific part to end the PET data import(Select StudyCard > Details on the PET acquisition protocol). 
### Dataset Detail UI:
PET Dataset Data and PET Dataset MetaData needed to be shown and edited here.



