# YAML Configuration File
The openWLE workflow uses a YAML configuration file to store the settings to be used during the analysis. The key-value nature of the YAML file helps organize all the necessary information and is easier to review and edit compared to other options.

The following sections provide descriptions for each section within the configuration followed by an example file to illustrate the expected formatting.

## General Details

The general details section contains information regarding the source of the aerodynamic data. This mostly includes metadata regarding the testing facility along with the type of test.

| Parameter name | Data type | Description |
| -------- | ------- | ------- |
| facility_name | str (metadata) | The name of the facility or computing resource which can help identify the source of the data. |
| facility_location | str (metadata) | The location of the facility or computing resource to help identify the facility used to conduct the tests. |
| test_date | str (metadata) | The date of the test to help with identification of the aerodynamic data. |
| author | str (metadata) | Name of the person that conducted or led the testing. |
| author_email | str (metadata) | The email address of the person that conducted or led the testing. |
| test_description| str (metadata) | A general description of the test to help inform others of the details of the test. |
| test_wind_angle | str (metadata) | The wind angles that were considered during the tests |
| test_geometric_scale | str (metadata) | The geometric scale of the test models used during the test. |
| test_time_scale | str (metadata) | The time scale of the test. |
| raw_data_directory| str | The file path to the directory where the aerodynamic data is stored. |
| raw_data_extension| str | The file extension for the files which contain the aerodynamic data. For openFOAM data, enter "''". |
| test_type | str | The test type to be used for the aerodynamic analysis. Currently, only pressureStudy has been fully implemented. |
| test_type | str (metadata) | Any notes that should be presented along with the test data to inform the subsequent users. | 

***

## Naming Config

The naming config section contains the details required to read and map the raw aerodynamic data in the `raw_data_directory`.  File names are typically encoded in a way that describes the content of the file. Depending on the encoding formatting, the file name may not contain meaningful information at first glance. The naming config process links the name of the raw aerodynamic data file with details related to the tests. Details include the building configuration, exposure conditions, and the wind angle of attack. Note that workflow expects the wind direction (`angle`) to be within the file name while the building configuration (`building_config`) and exposure (`exposure`) are optional.

To illustrate this concept better, an example is present. In this example, two building configuration are assumed: **B01** for a tall building 1 and **B02** for tall building 2. Furthermore, three different exposures are considered: open terrain (**E01**) , suburban terrain (**E02**), and urban terrain (**E03**). Finally, 5 unique wind directions are considered, starting at 0&deg; incrementing by 10&deg; to 40&deg;. The wind direction is represented in the file name by an integer where 0&deg; is **000**, 10&deg; is **001**, until 40&deg; is **004**. The following table provides a summary:

| Parameter Name  | File name   | Human-readable  |
| --- | --- | --- |
| `building_config` | B01 | tall building 1 |
| `building_config` | B02 | tall building 2 |
| `exposure` | E01 | Open Terrain|
| `exposure` | E02 | Suburban Terrain|
| `exposure` | E03 | Urban Terrain|
| `angle` | A000 | 0&deg; |
| `angle` | A001 | 10&deg; |
| `angle` | A002 | 20&deg; |
| `angle` | A003 | 30&deg; |
| `angle` | A004 | 40&deg; |

Based on the details above, the following example file name: **_ExampleData_B01_E02_A003.csv_** would contain aerodynamic data from a test using the tall building 1 model (**_B01_**), using a suburban wind profile (**_E02_**) for a wind direction 30&deg; (**_A003_**).

The following table provides a description of the parameter found in the naming_config section:

| Parameter name | Data type | Description |
| -------- | ------- | ------- |
| delimiter | str | The symbol used to separate the parameters found in the aerodynamic file name. If this is left blank, a position-based approach to separating the parameters will be taken. |
| naming_order | List\[str\] | The order in which parameters will be found in the file name. |
| naming_type | List\[str\] | The python function name used to transform the parameter. i.e. `int` for `angle` or `str` for `building_config`. |
| sample_regex | str | An str while maps the location of the parameters within the file name. The __*__ symbol indicates the location of the substrings within the file name. The number of unique substrings within the file name should equal the number of parameter in the `naming_order` parameter. |
| naming_dict | dict | A dictionary for each parameters (`building_config`, `exposure`, and `angle`) along with the values found in the raw data file name and the respective human-readable value. See the example below for the formatting.|

***

## Example Configuration File

```YAML
#%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
#OpenWTS Configuration File
#%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

# This section contains the general information regarding the study
- general_details:
    facility_name: 'HPC'
    facility_location: 'Online'
    test_date: '2021-04-30'
    author: 'Chris'
    author_email: 'example@email.ca'
    test_description: 'LES simulation of CAARC building using openFOAM-8'
    # Starting test angle
    test_wind_angle: 0
    test_geometric_scale: 1:400
    test_time_scale: 1:100
    # The directory path which contains the aerodynamic data to be processed
    raw_data_directory: 'pressure_taps'
    # The extension of the aerodynamic data
    raw_data_extension: 'csv'
    # The type of aerodynamic test that was performed. Currently only pressureStudy is available
    test_type: pressureStudy
    notes: ''

# Contains the details regarding the aerodynamic naming format
# It is common to save the aerodynamic data with a name that contains information about the test.
# Example file name: Example_000.csv
# This example assumes the number represents the wind angle of attack for the simulation.
- name_config:
    # Indicated what separated the parameter in the name.
    delimiter: '_'
    # Indicates the order that the parameters appear in the file name
    # The wind direction is required while the building configuration and exposure are optional
    naming_order: [angle]
    # The Python function used to process the parameter in the name
    naming_type: [int]
    # The locations of the parameters within the file name. The * symbols indicate which 
    # substring to use to identify the parameter
    sample_regex: Example_***

    # This provides the translation between the file name and the parameter used for the analysis
    # In this example, we are linking the integer in the file name with a wind direction
    # Additional dictionaries can be provide if multiple building configs or exposures are
    # considered
    naming_dict:
        # The building_config provided here must be found in the "study_config" section as well
        building_config: CAARC
        # The exposure provided here must be found in the "wind_profile" section as well
        exposure: OpenTerrain
        angle: {
            0: 0,
            1: 10,
            2: 20,
            3: 30,
            4: 40,
            5: 45,
            6: 50,
            7: 60,
            8: 70,
            9: 80,
            10: 90,
        }
        
# Details used as part of the climate study using Canadian Weather Stataion data provided by
# ECCC
- climate_config:
    # Determines how the weather stations are select. Options include 'Automatic' and 'Manual'
    # Automatic will all the stations within a selected radius around the site location
    # The station_radius must be provided
    # Manual used the station_ids, start_dates, and end_dates provided
    climate_data: Manual
    # Coordinates of the study site
    site_location: [43.65, -79.54]
    # Station Ids to obtain data from
    stations_ids: [5097,51459]
    # The start dates for each weather station used when downloading data
    start_dates: ['Jan1953','May2013']
    # The end dates for each weather station used when downloading data
    end_dates: ['Mar1953','Jul2013']

# The parameters used to generate the mean velocity profile for re-referencing
- wind_profile:
    # The name of the exposure profile. This must match the profile provided in the 
    # naming_config. Multiple exposures can be provided in this section
    - OpenTerrain:
        # The profile type: Logarithmic or Power Law. 
        # The logarithmic profile required roughness_length and latitude
        # The power law requires alpha
        - profile_type: 'Logarithmic'
        - roughness_length: 0.03
        - latitude: 43.0096
        # optional parameter
        - zero_plane_displacement: 0.0
        # Both profiles require a reference velocity and reference height
        - u_ref: 15
        - z_ref: 182.88

# All the details related to study. Each building config found in the naming_config must be present
- study_config:
    - CAARC:
        # Details that help user identify each study.
        - study_details:
            description: 'Test of a building in an open exposure using OpenFOAM'
            notes: 'Test of a building in an open exposure using OpenFOAM'
        # Details related to the building's geometry
        - building_config: 
            building_origin: [0, 0, 0]
            x_axis: [1, 0, 0]
            y_axis: [0, 1, 0]
            z_axis: [0, 0, 1]
            building_height: 182.88
            number_of_floors: 60
            # Some first/ground floors are a different height compared to the remaining floors
            # This option allows for a different first/ground floor height to be selected
            first_floor_height: 3.048
            # Determines the surface import method. This is currently a placeholder 
            surface_import: null
            # A list of all the exterior surfaces of the building
            surfaces:
                # Name of the surface
                - north:
                    # The 3D points that define the surface perimeter
                    bounding_vertices: [[-15.24, -22.86, 0], 
                                        [-15.24, 22.86, 0], 
                                        [-15.24, 22.86, 182.88], 
                                        [-15.24, -22.86, 182.88]]
                    # The tangent 3D vectors used to define the normal vector 
                    tangent_vector_1: [0, -1, 0]
                    tangent_vector_2: [0, 0, 1]
                    The local origin of the surface
                    origin: [-15.24, 0, 0]
                - east:
                    bounding_vertices: [[-15.24, 22.86, 0], 
                                        [15.24, 22.86, 0], 
                                        [15.24, 22.86, 182.88], 
                                        [-15.24, 22.86, 182.88]]
                    tangent_vector_1: [1, 0, 0]
                    tangent_vector_2: [0, 0, 1]
                    origin: [0, 22.86, 0]
                - south:
                    bounding_vertices: [[15.24, 22.86, 0], 
                                        [15.24, -22.86, 0], 
                                        [15.24, -22.86, 182.88], 
                                        [15.24, 22.86, 182.88]]
                    tangent_vector_1: [0, 1, 0]
                    tangent_vector_2: [0, 0, 1]
                    origin: [15.24, 0, 0]
                - west:
                    bounding_vertices: [[15.24, -22.86, 0], 
                                        [-15.24, -22.86, 0], 
                                        [-15.24, -22.86, 182.88], 
                                        [15.24, -22.86, 182.88]]
                    tangent_vector_1: [-1, 0, 0]
                    tangent_vector_2: [0, 0, 1]
                    origin: [0, -22.86,0]
                - roof:
                    bounding_vertices: [[-15.24, -22.86, 182.88], 
                                        [-15.24, 22.86, 182.88], 
                                        [15.24, 22.86, 182.88], 
                                        [15.24, -22.86, 182.88]]
                    tangent_vector_1: [1, 0, 0]
                    tangent_vector_2: [0, 1, 0]
                    origin: [0, 0, 182.88]

        # Details related to the pressure study portion of the wind load evaluation study
        - pressure_study:
            # The first tap id
            starting_tap: 101
            # A list of the pressure taps that have been identified as missing and need to be 
            # estimated
            missing_taps: []
            If a scanner seems to be causing problems, provide the id for record-keeping
            problem_scanner: []
            # The method of import the pressure tap locations. Currently only List is available
            # which reads from a text file
            tap_input_method: List
            tap_layout_file : '/Test_Config/Pressure_Tap_Mapping/Pressure_Tap_Layout_List.txt'
            # The full-scale height of the probe during the test to computed the C_p values
            recorded_reference_height: 182.88
            # The new reference height that the C_p values should be re-referenced to
            new_reference_height: 182.88
            # Details describing the raw data imported
            raw_data_config:
                # What type of data is being imported: pressure or cp
                raw_data_type: pressure
                # The importing method. Currently only openfoam or csv is available
                raw_data_import_method: openFoam
                # If pressure is selected, the mean velocity taken at the recorded reference height is required to convert the pressures into Cps
                raw_data_ref_velocity: 16.52
                # The reference pressure. This can either be a float value or a file path to the folder containing the probe 
                # from openfoam while is used to determine static pressure
                raw_data_ref_pressure: 'reference_static_pressure'
                # The probe index if multiple probes available in the openfoam probe data
                raw_data_ref_pressure_index: 38
                # The reference air density
                raw_data_ref_density: 1.225
            scanner_type: ''
            # The number of channels each scanner has. Used to help generate tap ids
            scanner_channel: 16
            # The sampling rate [Hz] of the pressure taps
            scanner_sampling_rate: 400

        # Details related to the structural loading
        - structural_loading:
            # Bool for if the base loads should be computed. If a structural analysis requires this data, ensure True is selected
            base_loading: True
            # Bool for if the floor by floor loads should be computed. If a structural analysis requires this data, ensure True is selected
            floor_loading: True
            # Design wind speed used to compute the loads 
            design_velocity: 22.1
            # The design air density used to compute the loads
            design_air_density: 1.225


        - structural_analysis:
            # structural analysis type: time_domain or frequency_domain  
            analysis_type: time_domain
            # What kind of loading will be applied. Currently only floor_loads have been added.
            loading_type: floor_loads
            # Directory path containing the structural properties. Structural properties are stored as csv files
            structural_properties_directory: '/Structural_properties'
            #The delimiter used within the csv files
            delimiter: ','
            # Details related to the time_domain_analysis. The time domain analysis is currently
            # based on the Newmark-beta method
            time_domain_analysis:
                # Beta value used in the newmark-beta method
                beta: 0.16666666666666666
                # gamma value used in the newmark-beta method
                gamma: 0.5
                # time step value used in the newmark-beta method
                time_step: 0.25

# Details related to the saving the processed data
- save_config:
    # The directory used to save the processed data 
    directory: '/save_data'
    # The base name used when saving the HDF5 file
    base_name: 'LES'
    overwrite: True
    # Which results to be saved in the HDF5 file
    results:
        raw_data: True
        climate_data: True
        wind_profile: True
        pressure_data: True
        structural_loading: True
        lumped_mass: True
        structural_analysis: True


- visualization_config:
    - settings:
        create_save_directory: True
        pickle: True

    - contour:
        function: mean
        save_directory: 'plots/contour_mean'
        wind_AOA: [0]
        starting_index: 800
        plot_options:
            fig_size: [16,12]
            value_lims: [-2 , 1]
            contour_line_color: '#0e1111'
            contour_line_number: 6
            plot_taps: False

     - time_history:
         data_type: displacement
         save_directory: 'plots/displacement_time_histories'
         direction: x
         floors: top
         wind_AOA: [0,45, 90]
         x_axis_factor: 0.1640
         plot_options:
             fig_size: [14,3]
             value_lims: [[0,200],[-0.3,0.3]]
             xlabel: '$tU_H/H$'
             ylabel: '$d_x \left[m\right]$'


     - directional:
         data_type: acceleration
         function: std
         save_directory: 'plots_v3/directional'
         plot_type: polar
         direction: x
         floors: top
         starting_index: 400
         skip_AOA: [45]
         plot_options:
             fig_size: [5,5]
             value_lims: [[0,90],[0,0.1]]
             xlabel: '$a_x \left[milli-g\right]$'
             ylabel: 
             inner_circle_size: 0.75

     - spectra:
         data_type: pressure_coefficient
         save_directory: 'plots/spectra/1402'
         reduced_spectra: True
         x_axis_factor: 0.00692
         wind_AOA: [0,45,90]
         tap_id: [1402]
         plot_options:
             fig_size: [6,4]
             value_lims: [[0.001,1],[0.001,1]]
             xlabel: '$fB/\overline{U_H}$'
             ylabel: '$fS_{C_p}(f)/{\sigma_{C_p}}^{2}$'

     - time_history:
         data_type: normalized_base_moment
         direction: x
         normalize_factor: 170401560.6
         wind_AOA: [0,45,90]
         save_directory: 'plots/base_moment/x'
         plot_options:
             fig_size: [8,2]
             value_lims: [[2,10],[-1.25,1.25]]
             xlabel: 'Time (s)'
             ylabel: '$C_{M_x}$'

     - ring:
         function: mean
         ring_number: 7
         wind_AOA: [0,]
         starting_index: 800
         starting_surface: north
         save_directory: 'plots/ring'
         plot_options:
             xlabel: null
             ylabel: 'Mean $C_p$'
             line_label: 'LES (Current)'
             line_style: '-r'
             value_lims: [null,[-1.5,2.0]]
             alphabetical_x_axis: True

```

