### Use Cases

- When local portal access is blocked by broken form on http://designsafe.dev/account/profile/edit/.

### Steps

1. Login to docker shell:
    ```sh
    docker exec -it des_django /bin/bash
    ```

2. Enter python shell:
    ```sh
    python manage.py shell
    ```

3. Find & Update your user:
    ```sh
    from django.contrib.auth import get_user_model
    my_user = get_user_model().objects.get(username="my_username")
    my_user.profile.update_required = False
    my_user.profile.save()
    ```

### Related

- [[How to Set Your User as Staff or Superuser]]