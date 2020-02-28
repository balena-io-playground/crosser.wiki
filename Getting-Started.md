1. Clone the repository

2. Install latest Rust

3. Create a new `app` folder inside the repository and add a `Dockerfile.template` file with the following contents:
```dockerfile
FROM balenalib/%%BALENA_MACHINE_NAME%%-debian

WORKDIR /app/build

RUN echo "%%BALENA_RELEASE_HASH%%" > %%BALENA_MACHINE_NAME%%-%%BALENA_ARCH%%-%%BALENA_RELEASE_HASH%%.txt

CMD ["sleep", "infinity"]
```

4. Create the following `crosser.ron` config file in the root of the repository:
```ron
(
    token: "<API_TOKEN>",
    name: "crosser",
    copy: (
        src: [
            "/app/build/*",
        ],
        dst: "build",
    ),
    targets: [
        (
            slug: "pi3-debian",
            device_type: "raspberrypi3",
            source: "app",
        ),
        (
            slug: "pi1-debian",
            device_type: "raspberry-pi",
            source: "app",
        ),
    ],
)
```

5. Replace the `<API_TOKEN>` in the config file with one from the dashboard.

6. Compile and run the application with `cargo run`.

7. Check the newly created `build` folder for the downloaded artifacts.
