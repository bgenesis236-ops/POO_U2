package poo;

public class PruebaAudioVisual {
    public static void main(String[] args) {
        System.out.println("=== Contenidos Audiovisuales ===");

        // Crear los objetos relacionados
        Actor actor1 = new Actor("Leonardo DiCaprio", 48);
        Temporada temporada1 = new Temporada(1, 10);
        Investigador investigador1 = new Investigador("Neil deGrasse Tyson", "Astronomía");

        // Crear los contenidos audiovisuales
        ContenidoAudiovisual[] contenidos = new ContenidoAudiovisual[4];
        contenidos[0] = new Pelicula("Inception", 148, "Ciencia Ficción", "Warner Bros", actor1);
        contenidos[1] = new SerieTV("Breaking Bad", 47, "Drama", "Sony Pictures", temporada1);
        contenidos[2] = new Documental("Cosmos", 60, "Ciencia", "National Geographic", investigador1);
        contenidos[3] = new Cortometraje("El Viaje", 20, "Drama", "Cine Independiente", "Festival de Cannes");

        // Mostrar los detalles de cada contenido
        for (ContenidoAudiovisual c : contenidos) {
            c.mostrarDetalles();
            System.out.println("--------------------------------");
        }
    }
}

// ========================= CLASES BASE ==========================

// Clase abstracta base
abstract class ContenidoAudiovisual {
    protected String titulo;
    protected int duracion;
    protected String genero;

    public ContenidoAudiovisual(String titulo, int duracion, String genero) {
        this.titulo = titulo;
        this.duracion = duracion;
        this.genero = genero;
    }

    public abstract void mostrarDetalles();
}

// ========================= SUBCLASES =============================

// Película
class Pelicula extends ContenidoAudiovisual {
    private String productora;
    private Actor actorPrincipal;

    public Pelicula(String titulo, int duracion, String genero, String productora, Actor actorPrincipal) {
        super(titulo, duracion, genero);
        this.productora = productora;
        this.actorPrincipal = actorPrincipal;
    }

    @Override
    public void mostrarDetalles() {
        System.out.println("🎬 Película: " + titulo);
        System.out.println("Duración: " + duracion + " min");
        System.out.println("Género: " + genero);
        System.out.println("Productora: " + productora);
        System.out.println("Actor principal: " + actorPrincipal.getNombre());
    }
}

// Serie de TV
class SerieTV extends ContenidoAudiovisual {
    private String productora;
    private Temporada temporada;

    public SerieTV(String titulo, int duracion, String genero, String productora, Temporada temporada) {
        super(titulo, duracion, genero);
        this.productora = productora;
        this.temporada = temporada;
    }

    @Override
    public void mostrarDetalles() {
        System.out.println("📺 Serie: " + titulo);
        System.out.println("Duración promedio: " + duracion + " min");
        System.out.println("Género: " + genero);
        System.out.println("Productora: " + productora);
        System.out.println("Temporada: " + temporada.getNumeroTemporada() + " con " +
                temporada.getNumeroEpisodios() + " episodios");
    }
}

// Documental
class Documental extends ContenidoAudiovisual {
    private String productora;
    private Investigador investigador;

    public Documental(String titulo, int duracion, String genero, String productora, Investigador investigador) {
        super(titulo, duracion, genero);
        this.productora = productora;
        this.investigador = investigador;
    }

    @Override
    public void mostrarDetalles() {
        System.out.println("🎥 Documental: " + titulo);
        System.out.println("Duración: " + duracion + " min");
        System.out.println("Género: " + genero);
        System.out.println("Productora: " + productora);
        System.out.println("Investigador: " + investigador.getNombre() +
                " (Área: " + investigador.getEspecialidad() + ")");
    }
}

// Cortometraje
class Cortometraje extends ContenidoAudiovisual {
    private String distribuidor;
    private String festival;

    public Cortometraje(String titulo, int duracion, String genero, String distribuidor, String festival) {
        super(titulo, duracion, genero);
        this.distribuidor = distribuidor;
        this.festival = festival;
    }

    @Override
    public void mostrarDetalles() {
        System.out.println("🎞️ Cortometraje: " + titulo);
        System.out.println("Duración: " + duracion + " min");
        System.out.println("Género: " + genero);
        System.out.println("Distribuidor: " + distribuidor);
        System.out.println("Presentado en: " + festival);
    }
}

// ========================= CLASES DE APOYO ======================

// Actor
class Actor {
    private String nombre;
    private int edad;

    public Actor(String nombre, int edad) {
        this.nombre = nombre;
        this.edad = edad;
    }

    public String getNombre() {
        return nombre;
    }

    public int getEdad() {
        return edad;
    }
}

// Temporada
class Temporada {
    private int numeroTemporada;
    private int numeroEpisodios;

    public Temporada(int numeroTemporada, int numeroEpisodios) {
        this.numeroTemporada = numeroTemporada;
        this.numeroEpisodios = numeroEpisodios;
    }

    public int getNumeroTemporada() {
        return numeroTemporada;
    }

    public int getNumeroEpisodios() {
        return numeroEpisodios;
    }
}

// Investigador
class Investigador {
    private String nombre;
    private String especialidad;

    public Investigador(String nombre, String especialidad) {
        this.nombre = nombre;
        this.especialidad = especialidad;
    }

    public String getNombre() {
        return nombre;
    }

    public String getEspecialidad() {
        return especialidad;
    }
}
