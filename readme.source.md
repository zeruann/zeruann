```aura width=860 height=280
<div style={{
  width: '100%', height: '100%', display: 'flex', flexDirection: 'column',
  fontFamily: 'Inter', overflow: 'hidden', borderRadius: 20,
  backgroundImage: 'linear-gradient(135deg, #FFF7FA 0%, #FBDDEB 55%, #E6DCFA 100%)',
  border: '2px solid #F8C8DC'
}}>
  <div style={{
    display: 'flex', alignItems: 'center', justifyContent: 'space-between',
    width: '100%', padding: '12px 20px',
    backgroundColor: 'rgba(255, 255, 255, 0.55)',
    borderBottom: '2px solid #F8C8DC'
  }}>
    <div style={{ display: 'flex', alignItems: 'center', gap: 8 }}>
      <div style={{ display: 'flex', width: 12, height: 12, borderRadius: 6, backgroundColor: '#FF9FC4' }} />
      <div style={{ display: 'flex', width: 12, height: 12, borderRadius: 6, backgroundColor: '#FFD1A9' }} />
      <div style={{ display: 'flex', width: 12, height: 12, borderRadius: 6, backgroundColor: '#C9B6F2' }} />
    </div>
    <div style={{ display: 'flex', fontSize: 13, fontWeight: 600, color: '#8A6478' }}>
      zeruann@github: ~
    </div>
    <div style={{ display: 'flex', width: 52 }} />
  </div>

  <div style={{
    display: 'flex', alignItems: 'center', width: '100%', flex: 1,
    padding: '24px 36px', gap: 32
  }}>
    <div style={{
      width: 120, height: 120, borderRadius: 60,
      backgroundImage: 'linear-gradient(135deg, #FF9FC4, #C9B6F2)',
      display: 'flex', alignItems: 'center', justifyContent: 'center', flexShrink: 0
    }}>
      <img src={github?.user?.avatarUrl ?? 'https://github.com/zeruann.png'} width={110} height={110} style={{ borderRadius: 55 }} />
    </div>

    <div style={{ display: 'flex', flexDirection: 'column', flex: 1, gap: 6 }}>
      <div style={{ display: 'flex', alignItems: 'baseline', gap: 12 }}>
        <div style={{ display: 'flex', fontSize: 32, fontWeight: 800, color: '#5A2A3A', letterSpacing: '-0.8px', lineHeight: 1.1 }}>
          {github?.user?.name || github?.user?.login || 'zeruann'}
        </div>
        <div style={{ display: 'flex', fontSize: 14, fontWeight: 600, color: '#C2467D' }}>
          @{github?.user?.login || 'zeruann'}
        </div>
      </div>

      <div style={{ display: 'flex', fontSize: 14, color: '#8A6478', marginBottom: 6 }}>
        A student passionate about building things
      </div>

      <div style={{ display: 'flex', flexDirection: 'column', gap: 4, fontSize: 13 }}>
        <div style={{ display: 'flex', gap: 8 }}>
          <div style={{ display: 'flex', width: 84, fontWeight: 700, color: '#C2467D' }}>frontend</div>
          <div style={{ display: 'flex', color: '#5A2A3A' }}>React · TypeScript · JavaScript · HTML · CSS</div>
        </div>
        <div style={{ display: 'flex', gap: 8 }}>
          <div style={{ display: 'flex', width: 84, fontWeight: 700, color: '#C2467D' }}>backend</div>
          <div style={{ display: 'flex', color: '#5A2A3A' }}>Node.js · MongoDB · C# · Python</div>
        </div>
        <div style={{ display: 'flex', gap: 8 }}>
          <div style={{ display: 'flex', width: 84, fontWeight: 700, color: '#C2467D' }}>design</div>
          <div style={{ display: 'flex', color: '#5A2A3A' }}>Figma</div>
        </div>
      </div>
    </div>
  </div>
</div>
```

```aura width=205 height=48 link="https://github.com/zeruann/hazelportfolio" inline align=center
<div style={{ display: 'flex', width: '100%', height: '100%', padding: '0 4px' }}>
  <div style={{ display: 'flex', alignItems: 'center', justifyContent: 'center', width: '100%', height: '100%', borderRadius: 12, backgroundColor: '#FFF3F8', border: '2px solid #F8C8DC', fontFamily: 'Inter', fontSize: 14, fontWeight: 700, color: '#5A2A3A' }}>
    ~/portfolio
  </div>
</div>
```
```aura width=205 height=48 link="https://github.com/zeruann/BayanUprisingJuanRevolution_LiwanagStudios" inline align=center
<div style={{ display: 'flex', width: '100%', height: '100%', padding: '0 4px' }}>
  <div style={{ display: 'flex', alignItems: 'center', justifyContent: 'center', width: '100%', height: '100%', borderRadius: 12, backgroundColor: '#FFF3F8', border: '2px solid #F8C8DC', fontFamily: 'Inter', fontSize: 14, fontWeight: 700, color: '#5A2A3A' }}>
    ~/bayan-uprising
  </div>
</div>
```
```aura width=205 height=48 link="https://github.com/zeruann/MediFind_RocketLabs" inline align=center
<div style={{ display: 'flex', width: '100%', height: '100%', padding: '0 4px' }}>
  <div style={{ display: 'flex', alignItems: 'center', justifyContent: 'center', width: '100%', height: '100%', borderRadius: 12, backgroundColor: '#FFF3F8', border: '2px solid #F8C8DC', fontFamily: 'Inter', fontSize: 14, fontWeight: 700, color: '#5A2A3A' }}>
    ~/medifind
  </div>
</div>
```
```aura width=205 height=48 link="https://github.com/zeruann" inline align=center
<div style={{ display: 'flex', width: '100%', height: '100%', padding: '0 4px' }}>
  <div style={{ display: 'flex', alignItems: 'center', justifyContent: 'center', width: '100%', height: '100%', borderRadius: 12, backgroundImage: 'linear-gradient(135deg, #FBDDEB, #E6DCFA)', border: '2px solid #F8C8DC', fontFamily: 'Inter', fontSize: 14, fontWeight: 700, color: '#5A2A3A' }}>
    ~/github
  </div>
</div>
```

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=zeruann&color=F8C8DC&style=flat-square&label=views" alt="Profile views" />
  <img src="https://img.shields.io/github/followers/zeruann?style=flat-square&color=F8C8DC&labelColor=5A2A3A&label=followers" alt="GitHub followers" />
  <img src="https://img.shields.io/github/stars/zeruann?style=flat-square&color=E6DCFA&labelColor=5A2A3A&label=stars" alt="GitHub stars" />
</p>

---

## Projects

```aura width=280 height=150 link="https://github.com/zeruann/hazelportfolio" inline align=center
<div style={{ display: 'flex', width: '100%', height: '100%', padding: '0 8px' }}>
<div style={{ display: 'flex', flexDirection: 'column', justifyContent: 'space-between', width: '100%', height: '100%', padding: 22, borderRadius: 20, backgroundImage: 'linear-gradient(135deg, #FFFFFF 0%, #FDEAF2 100%)', border: '2px solid #F8C8DC', fontFamily: 'Inter' }}>
  <div style={{ display: 'flex', flexDirection: 'column' }}>
    <div style={{ display: 'flex', fontSize: 20, fontWeight: 800, color: '#5A2A3A' }}>hazelportfolio</div>
    <div style={{ display: 'flex', fontSize: 14, color: '#8A6478', marginTop: 8 }}>Portfolio</div>
  </div>
  <div style={{ display: 'flex', fontSize: 14, fontWeight: 600, color: '#C2467D' }}>HTML</div>
</div>
</div>
```
```aura width=280 height=150 link="https://github.com/zeruann/BayanUprisingJuanRevolution_LiwanagStudios" inline align=center
<div style={{ display: 'flex', width: '100%', height: '100%', padding: '0 8px' }}>
<div style={{ display: 'flex', flexDirection: 'column', justifyContent: 'space-between', width: '100%', height: '100%', padding: 22, borderRadius: 20, backgroundImage: 'linear-gradient(135deg, #FFFFFF 0%, #FDEAF2 100%)', border: '2px solid #F8C8DC', fontFamily: 'Inter' }}>
  <div style={{ display: 'flex', flexDirection: 'column' }}>
    <div style={{ display: 'flex', fontSize: 20, fontWeight: 800, color: '#5A2A3A' }}>Bayan Uprising</div>
    <div style={{ display: 'flex', fontSize: 14, color: '#8A6478', marginTop: 8 }}>T140</div>
  </div>
  <div style={{ display: 'flex', fontSize: 14, fontWeight: 600, color: '#C2467D' }}>Java</div>
</div>
</div>
```
```aura width=280 height=150 link="https://github.com/zeruann/MediFind_RocketLabs" inline align=center
<div style={{ display: 'flex', width: '100%', height: '100%', padding: '0 8px' }}>
<div style={{ display: 'flex', flexDirection: 'column', justifyContent: 'space-between', width: '100%', height: '100%', padding: 22, borderRadius: 20, backgroundImage: 'linear-gradient(135deg, #FFFFFF 0%, #FDEAF2 100%)', border: '2px solid #F8C8DC', fontFamily: 'Inter' }}>
  <div style={{ display: 'flex', flexDirection: 'column' }}>
    <div style={{ display: 'flex', fontSize: 20, fontWeight: 800, color: '#5A2A3A' }}>MediFind RocketLabs</div>
    <div style={{ display: 'flex', fontSize: 14, color: '#8A6478', marginTop: 8 }}>Team project (fork)</div>
  </div>
  <div style={{ display: 'flex', fontSize: 14, fontWeight: 600, color: '#C2467D' }}>PHP</div>
</div>
</div>
```

---

## Stats & Activity

<p align="center">
  <img src="https://github-readme-streak-stats-eight.vercel.app/?user=zeruann&background=FFF3F8&border=F8C8DC&stroke=F8C8DC&ring=C2467D&fire=C2467D&currStreakNum=5A2A3A&sideNums=5A2A3A&currStreakLabel=C2467D&sideLabels=8A6478&dates=8A6478&border_radius=16&short_numbers=true" alt="GitHub Streak" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=zeruann&bg_color=FFF3F8&color=5A2A3A&line=C2467D&point=5A2A3A&area=true&area_color=F8C8DC&hide_border=true&radius=16" alt="Activity Graph" />
</p>

---

## Toolbox

```aura width=860 height=110
<div style={{ display: 'flex', flexWrap: 'wrap', alignItems: 'center', justifyContent: 'center', width: '100%', height: '100%', gap: 10, padding: 12, borderRadius: 20, backgroundImage: 'linear-gradient(135deg, #FFF7FA 0%, #FBDDEB 55%, #E6DCFA 100%)', border: '2px solid #F8C8DC', fontFamily: 'Inter' }}>
  {['React', 'TypeScript', 'JavaScript', 'Node.js', 'MongoDB', 'C#', 'Python', 'Figma', 'HTML', 'CSS'].map(function(t) {
    return (
      <div key={t} style={{ display: 'flex', padding: '8px 18px', borderRadius: 999, backgroundColor: '#FFFFFF', border: '2px solid #F8C8DC', color: '#5A2A3A', fontSize: 15, fontWeight: 600 }}>{t}</div>
    );
  })}
</div>
```


---

## Stats & Activity

<p align="center">
  <img src="https://github-readme-streak-stats-eight.vercel.app/?user=zeruann&background=FFF3F8&border=F8C8DC&stroke=F8C8DC&ring=C2467D&fire=C2467D&currStreakNum=5A2A3A&sideNums=5A2A3A&currStreakLabel=C2467D&sideLabels=8A6478&dates=8A6478&border_radius=16&short_numbers=true" alt="GitHub Streak" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=zeruann&bg_color=FFF3F8&color=5A2A3A&line=C2467D&point=5A2A3A&area=true&area_color=F8C8DC&hide_border=true&radius=16" alt="Activity Graph" />
</p>

---

## Toolbox

```aura width=860 height=110
<div style={{ display: 'flex', flexWrap: 'wrap', alignItems: 'center', justifyContent: 'center', width: '100%', height: '100%', gap: 10, padding: 12, borderRadius: 20, backgroundImage: 'linear-gradient(135deg, #FFF7FA 0%, #FBDDEB 55%, #E6DCFA 100%)', border: '2px solid #F8C8DC', fontFamily: 'Inter' }}>
  {['React', 'TypeScript', 'JavaScript', 'Node.js', 'MongoDB', 'C#', 'Python', 'Figma', 'HTML', 'CSS'].map(function(t) {
    return (
      <div key={t} style={{ display: 'flex', padding: '8px 18px', borderRadius: 999, backgroundColor: '#FFFFFF', border: '2px solid #F8C8DC', color: '#5A2A3A', fontSize: 15, fontWeight: 600 }}>{t}</div>
    );
  })}
</div>
```