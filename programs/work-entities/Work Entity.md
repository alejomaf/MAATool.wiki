

# What is the depth?

The depth is a tricky concept inside the MAATool. It defines the different levels of work entities inside a program.

Work entities are contained by a program, and work entities can contain other work entities. This nesting of work entities is what we call the depth.

![Work entities contained by a program](/programs/work-entities/assets/work_entities_contained_by_program.png)

This depth can be defined at the program level and in the work entity level. The depth of a program defines the maximum depth of the work entities that can be created inside the program. The depth of a work entity defines the maximum depth of the work entities that can be created inside that work entity.

![Depth](/programs/work-entities/assets/depth_configuration.png)

## How to configure the depth of a program?

To configure the depth of a program, follow these steps:

1. In the program details page, click on the left bottom corner where it says "Management".
    ![Click on Management](/programs/work-entities/assets/set-depth-in-program/click_on_program_management.png)
2. In the management page, click on the "Work Entity Types" tab.
    ![Click on Work entity type](/programs/work-entities/assets/set-depth-in-program/click_on_work_entity_types_config.png)
3. Set the name of the work entity type, the depth will be automatically set to the next number available. This name must be written in plural. Then click on "Create".
    ![Set the work entity type](/programs/work-entities/assets/set-depth-in-program/create_new_work_entity_type.png)
4. Refresh the page ([¿How to refresh the page?](https://www.wikihow.com/Refresh-a-Page)) and you will see the new work entity type created.
    ![New work entity type](/programs/work-entities/assets/set-depth-in-program/work_entity_type_created.png)

## How to configure the depth of a work entity?

To configure the depth of a work entity, follow these steps:

1. Open the work entity menu, that is in the left side of the sidebar work entity name.
    ![Open the work entity menu](/programs/work-entities/assets/set-depth-in-work-entity/click_on_work_entity_menu.png)
2. Click on the "Configuration" option.
    ![Click on Configuration](/programs/work-entities/assets/set-depth-in-work-entity/click_on_work_entity_configuration.png)
3. Set the name of the work entity type, the depth will be automatically set to the next number available. This name must be written in plural. Then click on "Create".
    - **CAUTION**: The first work entity type must be the same as the program work entity type if you don't want to rename it. The next work entity types can be different.
    ![Set the work entity type](/programs/work-entities/assets/set-depth-in-work-entity/set_own_work_entity_type_group_in_work_entity.png)
4. Refresh the page ([¿How to refresh the page?](https://www.wikihow.com/Refresh-a-Page)) and you will see the new work entity type created.
    ![New work entity type](/programs/work-entities/assets/set-depth-in-work-entity/sub_work_entity_type_created.png)