# Wp Pet Adoption (Custom Post Type)

1. Fist create a `Page` named "Pet Adoption".
   2.Then uncomment the code in plugin page and reload admin dashboard to automatically insert pets

```

// add_action('admin_head', 'insertPetPosts');

// function insertPetPosts()
// {
//   for ($i = 0; $i < 84000; $i++) {
//     $pet = generatePet();

//     wp_insert_post(array(
//       'post_type' => 'pet',
//       'post_title' => $pet['name'],
//       'post_status' => 'publish',
//       'meta_input' => array(
//         'species' => $pet['species'],
//         'favFood' => $pet['favFood'],
//         'birthYear' => $pet['birthyear'],
//         'weight' => $pet['weight'],
//         'favColor' => $pet['favColor'],
//         'favHobby' => $pet['favHobby']
//       )
//     ));
//   }
// }


```

3. After running this code again comment this code it will create lot's of pets and restart your website again.
